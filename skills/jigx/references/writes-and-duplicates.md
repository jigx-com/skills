# Writes, Retries And Duplicate Prevention

Trace duplicate taps, overlapping dispatchers, unstable IDs and replay after a
lost response. Follow the app's existing submission policy. Use the Jigx
offline sync reference for dispatch ordering and revision acknowledgment
when available. Integration references define the endpoint's success evidence.

## Identity and dispatch

- Generate a stable local record ID once. Keep it across edits and reopen.
  Give each child a persistent ID independent of display order. Avoid generating
  a fresh ID on every tap or re-evaluation of `initialValue`.
- Store a server-assigned key separately. One record can have several operations.
  Where the server supports idempotency, reuse its key for the same operation
  and payload across retries. Use a fresh key for the next distinct operation.
- Commit local edits first. Reuse the existing dispatcher. Claim only eligible
  work with a conditional transition and send only when that claim succeeds.
  On restart, check retained runtime work before reclaiming a stale attempt.
- Protect dirty, pending, failed, temporary and in-flight work on refresh.

## Retry policy for writes

Classify the actual endpoint result. Keep one retry owner and preserve the
attempt and its sent revision. Never clear newer edits when an older reply arrives.

| Evidence | Action |
| --- | --- |
| Final success confirmed for this operation | Persist the receipt and remote keys. Release only satisfied dependencies. |
| 202 or pending business action | Persist the operation handle. Use the endpoint's bounded completion protocol and resume after restart. |
| Proven rejection before processing, including a documented 429 | Honor Retry-After when present. Use bounded backoff with the existing owner. |
| Validation, authorization or version conflict | Preserve work. Repair the input, session or version before continuing. |
| Timeout, 5xx, disconnect or ambiguous acknowledgment | Treat as uncertain. Reconcile the original operation by stable evidence or use documented idempotent replay. A failed lookup or missing row alone cannot prove the write failed. |
| Still inconclusive | Keep the draft and dependent work blocked for review. |

Avoid an extra lookup before every healthy create. Use a preflight when the
contract requires one or recovery needs evidence. Never layer an application
retry on top of a live provider retry. Manual flows require submission.
Reconnect can resume previously authorized work.

## Double tap and concurrent runs

- A claimed queue row is the strongest guard: a second dispatcher finds nothing to claim.
- Without a queue, set an `isSubmitting` jig state key before the first call, disable the
  submit control with it, and reset it when the flow ends. Declare the key on the screen.
- Do not rely on navigation removing the button; a second tap lands first.

## The runtime replay problem

Check how the supported build handles a persisted `processing` command after
termination. If the runtime owns replay, avoid a second invocation. Where
a server could commit twice, use a server-enforced key or reconcile before
replaying. A client check alone cannot prevent simultaneous creates.

## Read side: stable ids

A REST read whose output transform sets no `id` makes the runtime key rows by a hash
(log warning: "entity ID missing, falling back to hash"). When the record changes, the
hash changes and the old row can sit beside the new one. Map a stable business key, or a
composite, to `id` in every output transform:

```yaml
outputTransform: |
  { "items": $map(value, function($i) {
      $merge([$i, {"id": $string($i.AccountNumber) & '-' & $string($i.BranchCode)}])
  }) }
```

## What to ask the API owner for

- An idempotency key on every create, with a unique constraint; a repeat returns the
  first result.
- A lookup by that key.
- Child rows created in the same call as the parent, or keyed to it.
- Whether a 504 from their gateway means the record was created (check their logs for one).

Asking for these is a request to the API owner; do not patch around a production endpoint
in the app.

## Finding existing duplicates

```sql
SELECT json_extract(data, '$.Reference') AS ref, COUNT(*) AS n
FROM [orders] GROUP BY ref HAVING n > 1
```

Report them. Removing them is the record owner's decision.

## Test matrix for one remote record per intended create

| Test | How |
| --- | --- |
| Double tap | tap submit twice quickly |
| Slow success | server commits, then returns 504 or drops the response |
| Kill during send | force-quit after the server commits, relaunch, retry three times |
| Offline then online | submit offline, reconnect, drain, drain again |
| Two entry points | start the app and press refresh together |
| Reconciliation fails | block the lookup after a lost reply. The row stays unconfirmed and no new create is sent |
| Same data twice | two genuinely different records with equal details both exist |
