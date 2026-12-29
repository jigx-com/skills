# Sync Orchestration

How the inbound sync is shaped: what runs at start, what runs later, and what stops a
bad run from cascading. The patterns come from a mature offline field-service solution
and from audits where one oversized sync caused most production errors. Outbound writes
and retries are in `writes-and-duplicates.md`.

## Gate on required context first

Resolve identity first. Before a scoped read, validate every filter it requires, such as user, employee number, branch or territory.

```yaml
expressions:
  initialized: |
    =$count(@ctx.datasources.loggedinuser) > 0
    and ($type(@ctx.datasources.loggedinuser.employeeID) = "string"
      ? $length($trim(@ctx.datasources.loggedinuser.employeeID)) > 0 : false)
```

When the gate fails, stop and show a clear message ("Your user has no employee number").
Do not run the sync with an empty filter: it produces full-table pulls or a 400 on every
call. Guard calls that need a later choice (customer, branch) until that choice exists.
Never mark a skipped or failed step as complete.

## Tier the sync

One action with dozens of concurrent `sync-entities` makes optional failures fail the
whole sync, contends for the device, and invites users to press refresh mid-run. Split:

| Tier | Contents | When |
| --- | --- | --- |
| Essential | user, today's work, the records the first screen lists | at start, sequential |
| Background | reference data and feature data, one group per feature | after the first screen is usable |
| On demand | a feature's own data | when that feature opens |

Include bounded data required on the first offline visit even if that screen
has never opened. Advertise readiness only after those rows are available.
Wait for the actual prerequisites of each group. A failure in an unrelated
optional group should leave independent work eligible.

Use feature flags from configuration to include or skip feature groups, so a customer who
does not use a feature does not download it.

## Run independent groups in parallel

Two sequential groups whose steps take 0.5–1 s each mostly wait on round trips. When one
group reads nothing the other writes, run them side by side: an `action.action-list` with
`isSequential: false` around the two groups, each group still sequential inside. Measured on a
simulator: first sync 39 s to 32 s on the same data. Before doing it:

- **Trace dependencies through every called action.** Grep each group's file *and every
  action it calls*, recursively, for `@ctx.datasources.*`. A reference-data group called an
  equipment refresh that filtered by the appointments' customers; in parallel it ran before
  the appointments existed, fetched nothing, and the run looked 10 s faster with 89 rows
  missing. Move such steps after the join.
- **Start every sync scope before either group.** `action.start-sync-scope` registers the
  steps a scope tracks. If it runs inside one group, the other group's first step can start
  before its scope exists, is never marked synced, and the scope stays `syncing` for good.
  Put the scope starts in their own action and run it first.
- **Share session cleanup only for a shared session.** Release a licensed
  session after all its requests finish, including failed and deferred work.
  Enqueuing a command does not finish its request. Standalone groups still
  release their own session. Local edits and stateless reads need no logout.
- **Check the server's limit.** Two groups mean two concurrent requests per user; confirm
  the backend allows it before going wider.
- **Compare row counts for every table** before and after (`run-and-track.md` in
  `jigx-performance`), not only the tables you watch.

## Incremental refresh

Use a server cursor or reliable modified field when available. Persist the
last completed checkpoint per account, source, address and filter. Freeze
the window while paging. Advance only when every page is applied or durably
deferred with its server version. A failed page must remain eligible.
Never infer completion from the largest timestamp in a mixed local cache.
Handle ties with stable pagination or a small overlap and idempotent merge.

Where delta is unavailable, bound the first and subsequent reads to the
product's scope. Reconcile removals separately. Absence from a partial
response never authorizes deletion of local edits or pending files.

Page large child sets with a continuation function in small batches (about 30) instead of
one large request; it avoids URL length limits and keeps requests short on slow networks.

## Optional interval refresh on focus

Store the last run per refresh action and compare on focus:

```sql
SELECT CASE
  WHEN count(*) = 0 OR max(json_extract(data, '$.LastRunDateTime')) IS NULL THEN 1
  WHEN datetime(max(json_extract(data, '$.LastRunDateTime')))
       < datetime('now', 'localtime', '-' || @intervalMinutes || ' minutes') THEN 1
  ELSE 0 END AS shouldRefresh
FROM [refreshRuns] WHERE id = @actionId
```

When focus refresh is part of the product, run a bounded check on `onFocus` only when `shouldRefresh = 1`, the device is online and no
earlier refresh error is unresolved; write `LastRunDateTime` with an upsert on success.

**Write the guard's value before anything that fires the guarded `onFocus`.** Steps in an
action list run in order, and navigating home (`go-to`, a tab switch) fires that screen's
`onFocus` at once. A sign-in action that switches home and only then records the last
sync time lets the home screen see no timestamp and sync everything a second time. Record
the timestamp (or the "synced" flag) first, then navigate. The audit cannot see this order;
a timed run shows it as a scope that starts twice (`track-load.py` warns, and
`sync_busy_s` doubles while time to ready does not move).
Make the interval configurable. A local `onTableChanged` event can also follow a local write.
Trace what triggered it before treating it as a server notification.

## Online guard

Check connectivity before dispatching an online-only read. Keep local saves,
queue admission and offline recovery available. Handle a disconnect after
the guard and leave skipped work eligible.

## Track progress with sync scopes

`action.start-sync-scope` records each `instanceId` with state `not started`, `syncing`,
`synced` or `failed` and its failure details. Drive progress, "in progress" and error
banners from datasources over that state rather than from solution-state flags. Report
the failing child entity, sanitized route and status. Omit headers and query values.

## Run once at a time

Initialisation and sync must be safe to start twice (app start plus a refresh button, two
screens). Make the work idempotent and guard it:

- Seed or reset tables with one upsert, not a delete followed by many inserts in a
  non-sequential group. That pattern caused hundreds of `UNIQUE constraint failed`
  errors in one audit.

  ```yaml
  statement: >-
    INSERT OR REPLACE INTO [steps] (id, data)
    SELECT json_extract(value, '$.id'), json_remove(value, '$.id') FROM json_each(@steps)
  parameters:
    steps: =$string([ {"id": "S1", "title": "Customers"}, … ])
  ```

  Pass the list as a JSON string; an array bound as one parameter can fail on a device.
- Guard with a running flag and disable the refresh control while a sync is active.

## Endpoints that fail permanently

Do not keep an endpoint that returns 404 in the general sync and never retry a 404: fix or
remove it, or move it to on-demand. Verify against the deployed API before calling it
missing.

## Recover an incomplete sync

If a checkpoint becomes unusable, support a confirmed, scoped refresh.
Preserve drafts, commands, attachments and uncertain receipts. Never clear
runtime queue tables or manufacture a successful checkpoint to unblock reads.

## Checklist

- [ ] Validate required context for scoped reads. Explain missing values.
- [ ] Essential, background and on-demand tiers; feature groups isolated.
- [ ] Independent groups in parallel, dependencies traced through called actions, scopes
      started before either group, licensed sessions released after actual use.
- [ ] Respect actual dependencies. Keep local work available offline.
- [ ] Completed checkpoint per scope or a bounded refresh when delta is unavailable.
- [ ] If used, gate interval reads on focus with the last successful refresh time.
- [ ] Idempotent initialisation; run-once guard; refresh disabled while running.
- [ ] No 404 endpoints in the general sync; failures name the child entity.
- [ ] Recovery preserves unsent work.
