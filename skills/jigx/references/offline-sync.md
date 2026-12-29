# Offline edits, dispatch and recovery

## Trace one record before changing the queue

Follow a real save from form to local commit, queue admission, provider request,
response operation and rendered state. List every other entry point (startup,
focus, table changes, reconnect, manual retry and file callbacks). For each,
record which tables it reads and writes and which event can run next.

- Keep one writer responsible for dispatch per operation. A local Save can record
  pending work. An explicit Submit can authorize later replay. Preserve the app's
  existing auto-sync or manual-submit contract. Opening a screen must not silently
  authorize an unsent draft.
- Reuse row state or the existing command queue when sufficient. Add a durable
  intent only for a real ordering, recovery or dependency requirement. Distinguish
  the app's intent, the runtime command and the remote receipt.
- Do not assume a sequential action list serializes background work across lists.
  Check what each action awaits in the target runtime. Queue admission, HTTP
  acceptance, persistence and business completion are separate milestones.

## Select what to send

Scope work by account, environment, entity and stable local ID. Carry parent
and child IDs, operation and ordering information through dispatch. Keep remote
IDs alongside local ones. If keys must change, migrate dependent references
together, including queued parameters.

| Situation | Decision |
| --- | --- |
| Three offline edits to an unsent record | Coalesce replaceable state for that record. Query the latest committed header and children when dispatch runs. |
| Start, edit and finish offline | Preserve action order and original event times. Do not collapse transitions or pull a later edit across a required boundary. |
| Another edit while revision A is in flight | Keep enough evidence of A to match its result. Acknowledge A only. Keep B dirty and eligible for one later send. |
| Inbound refresh or partial page | Merge clean fields only. Protect drafts, children, pending deletes and files at persistence time. Absence from a filtered page cannot establish deletion. |
| Parent accepted but child correlation ambiguous | Preserve local links, stop dependent writes and offer repair. Never match by list position. |

Do not confuse the last acknowledged server baseline, the values actually sent
and the current edit. A revision or existing attempt key can distinguish them.
Initialize absent legacy counters consistently at both comparison and increment.
Never reset an existing counter on refresh. Preserve old command names and
parameter shapes until devices with older work have a safe migration path.

## Keep dispatch bounded

1. Check dependencies and scope before enqueueing. If two triggers can select
   the same pending item, use the existing atomic claim or equivalent conditional
   transition. For example, update only a still-pending row at the selected
   revision and dispatch only if that update won. A prior SELECT alone races.
2. Use deterministic order (persisted sequence and stable tie-breaker). A
   timestamp alone can tie. Block only dependent work on a failure. Define how
   other records advance and how an interrupted claim is recovered.
3. Match success and failure to the claimed attempt. Ignore stale callbacks.
   Before reclaiming an expired item, check for matching live work. A timeout
   is not proof the remote operation failed.
4. Stop when there is no eligible work. A listener that writes its own watched
   table needs a state transition that makes the next evaluation ineligible.
   Avoid no-op writes, timer loops and competing reconnect drains. Test two
   simultaneous triggers and let the app sit idle after success and failure.

## Decide when to retry

Inspect the supported runtime's queue states and error callbacks. Test an actual
disconnect, a rejected response and process death. A failed command may remain
terminal or be removed. Reconnect alone does not establish that it will run again.
Never edit internal queue tables as an application retry strategy.

Distinguish the record ID from the operation it identifies. A server-supported
idempotency key stays fixed for replays of one operation. A later edit may
require a new key even on the same record. Preserve the original attempt's
payload identity when the provider replays it. Dispatch a newer revision
separately after reconciliation.

- **Known unsent or transient rejection** — use one retry owner. Respect backoff,
  retry limits and Retry-After where supplied. Do not layer a second retry loop
  over provider retries. Allow a scoped manual retry after exhaustion.
- **Unknown outcome** — for a possible committed write, use a supported idempotency
  key or reconcile the original attempt on the uncertain path only. On a proven
  match adopt its identity and preserve subsequent edits. Retry only if safe.
  If evidence is insufficient, keep the draft and show a repair action.
- **Validation, access or conflict** — show an actionable message, retain the
  work and gate dependent actions. Do not replay unchanged invalid data.
- **Accepted for processing** — for an asynchronous response such as HTTP
  202, persist the operation handle and follow the endpoint's bounded status
  protocol. Do not resubmit while waiting for completion.
- **Confirmed** — record the result before releasing dependent work. Removing an
  error or a command is not proof. Show any remaining file or child work separately.

Avoid a verification read after every healthy save. Count actual requests,
including guards and retries, against the previous flow. See
[REST execution](rest-execution.md) and [device tests](runtime-verification.md).

## Diagnose a stalled command

Use supported diagnostics on the target runtime. When available, inspect
`_commandQueue` read-only for provider, command type, function, parent key,
attempt and state. The parameter named `id` may belong to a child. Correlate
queued, processing, waiting and failed commands with `_syncStatus` and the
application's own receipt. A removed command or an old success for the same
function cannot identify this attempt. Do not expose raw command payloads.
Troubleshooting access is not a reason to subscribe every screen to queue
changes.

For example, Save A goes out and times out. B is saved while offline. At
reconnect, compare the evidence for A to A, not to B. If A succeeded, adopt
any assigned IDs and advance the baseline for the fields sent. Keep B visible
and send only its remaining changes. If another writer changed the same field
and no reliable version or correlation key exists, preserve B for review.
