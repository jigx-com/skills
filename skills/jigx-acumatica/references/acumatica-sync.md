# Acumatica Sync

## Storage and ownership

Use the generic Jigx `datasources.md` storage rules. Keep Acumatica-owned drafts
and caches device-local unless deliberately shared. With the SDK use
`.local(table, 'save')` or the corresponding local provider on submit.
Dynamic Data reference sets can coexist with those drafts.

When correcting an existing default-table implementation, migrate existing rows
before sync without changing IDs. Preserve draft/signature/file data and storage
metadata. Write an idempotent migration marker after all copies. Block submission
until the marker exists and return a visible not-ready result from preflight. Do not
rely on a false REST `when` or a thrown expression: either can become a successful
no-op in the runtime. Use a supported migration path for obsolete commands. Preserve
REST commands and in-flight work. Do not delete internal queue rows manually.

For a new manual-submit flow keep edits local until Submit. For an existing
auto-sync flow preserve the user's authorization boundary. A committed Save
may authorize later dispatch. A reconnect can resume this work without another
tap. A screen focus, lookup refresh or partial form edit must not authorize a
new write. Keep inbound refresh independent from outbound dispatch.

## Offline Batch Create/Update Rule

When the user asks for "offline batch", "save offline", "upload pending", "sync later",
or similar wording for an Acumatica entity, use one local table for that entity by
default.

For example, if the app already syncs Acumatica customers into `customers`, then new
local customers must also be saved into `customers`:

- save new local rows into the same entity table with `Remote: "new"`
- save edits to previously synced rows into the same entity table with `Remote: "dirty"`
- select pending rows using the legacy-safe defaults under [Remote Field](#remote-field)
- call Acumatica from a centralized sync/upload action with `executeEntities`
- merge the confirmed response into the same table. Set `Remote: "remote"` and a sync timestamp only for the matching revision with no newer edits

Do not introduce a separate table such as `customerCreateQueue`, `customer-create-queue`,
or `pendingCustomers` for the same entity unless the business process requires a
different record shape that is not the entity cache. If a separate table is used, state
the reason before implementing it.

Inbound sync for the same table must normally use `upsert-merge`, not `delete-insert`,
because `delete-insert` can remove local `Remote: "new"` or `Remote: "dirty"` rows that
have not been sent yet.

`upsert-merge` alone does not protect a matching dirty row. Exclude local new,
dirty, pending-delete and actively edited rows from inbound updates at the point
of persistence, including each child table. Preserve their stable IDs and dirty
markers until the matching outbound save is confirmed. A clean parent flag does
not prove its children are safe to replace. For isolated temporary editing scopes,
protect the saved aggregate while that scope is active without marking an untouched
record as pending submission; release that protection on Save/Cancel or recovery
of an abandoned editing scope.

Bound document refresh by the product's chosen date field and window (for example,
documents created in the last four weeks). Capture the cutoff once per refresh and
reuse it across pages; fetch related rows for that parent set, not unrelated history.
Creation-date windows intentionally exclude older documents modified recently. Use
a modification watermark only when that is the requested policy. Reference lookups
may need their own scope. A row absent from a page or date window is not evidence
of remote deletion: retain local new/dirty records regardless of age, and perform
any cache eviction or confirmed remote-deletion reconciliation separately with
the same edit, child and pending-command protections.
For larger parent-child entities, prefer normalized local tables over one large cached
JSON document when users edit children offline. REST functions can assemble the
Acumatica JSON shape from normalized local rows at sync time.

## Remote Field

Use `Remote` only for sync tracking:

- `new` - created locally and never synced
- `dirty` - previously synced but edited locally
- `remote` - in sync with Acumatica

Do not overload `Remote` to mean "draft" or "not complete". Use separate business
state fields for draft/readiness.

Default missing `Remote` values deliberately. For existing cached rows that came from
Acumatica before the app tracked `Remote`, default missing values to `remote` in pending
selectors so old synced rows are not accidentally uploaded as new records.

```sql
WHERE COALESCE(json_extract(data, '$.Remote'), 'remote') != 'remote'
```

If the project stores wrapped data shapes, include the actual path used by the table,
for example `json_extract(data, '$.data.Remote')`.

Some legacy Jigx apps use boolean `Remote` markers during refresh. When adding dirty
guards to an existing project, inspect how the table currently stores `Remote` before
writing selectors. Treat `LocalDirty`, `SyncStatus`, `data_location`, temp IDs, and
explicit delete markers as stronger signals than a legacy refresh marker.

## Dirty-Aware Inbound Refresh

Inbound refresh is allowed to read Acumatica while the user has connectivity, but it
must not erase work collected locally.

Use guards like:

```sql
COALESCE(json_extract(data, '$.LocalDirty'), 0) != 1
AND COALESCE(json_extract(data, '$.SyncStatus'), '') NOT IN ('pending', 'failed')
AND COALESCE(json_extract(data, '$.data_location'), '') NOT IN ('local', 'deleted')
AND id NOT LIKE '\_tmp%' ESCAPE '\'
```

Recommended pattern:

1. Reuse the existing read or delta response where possible. Use a separate lightweight change indicator only when the flow needs one.
2. Compare it to a committed read watermark that is not derived from dirty local rows.
3. Show pending server changes when user action is needed.
4. Refresh only safe records or safe child rows.
5. Hold the checkpoint for that inquiry and address until every page has been
   applied or the blocked changes and server versions are durably deferred.
   Never derive it from the newest local row.
6. Make blocked changes visible to the user instead of hiding the banner.

If cleanup removes remote records that are now inactive or deleted, first identify the
safe parent set that has no dirty children, pending commands, or pending files. Delete
children only for that safe set, then delete the parents.

## Queue ownership

Use the generic `offline-sync.md` decision table. A pending entity and a runtime
command do not require a second business queue. Reuse stable document IDs and
query the latest committed lines in the function. See [Detail writes](acumatica-writes.md).
Keep ordered business actions separate from replaceable edits.

## Syncable State

Only sync records that satisfy business readiness. For example, a parent order may
require minimum header fields and at least one line item.

## Stable Local And Remote Keys

Preserve the local parent ID and store the returned remote key separately when
children and queued commands already use that local ID. Build API references from
the stored remote key after the parent save succeeds.

If an existing app deliberately replaces local keys, update child rows and queued
references together before allowing dependent writes. Never replace only the parent
row ID and leave children or retry commands pointing at the old ID.

When Acumatica can accept parent plus children in one aggregate REST call and returns
enough child data to correlate safely, prefer that single call. Keep files separate
because file upload endpoints usually require real remote IDs or NoteIDs.

Use a local correlator for new child rows when remote IDs are not known yet. After the
parent response:

- update child rows with remote IDs and parent keys
- update file queue rows waiting on that parent or child
- update operation queue rows that still contain temp IDs
- leave unresolved children/files queued if correlation is ambiguous

Never overwrite a temp ID in one table without replacing references in dependent
tables and queued commands.

## Dependent Offline Creates

When one new record requires another record's Acumatica ID, save the related local
records with stable IDs and queue their writes in dependency order. For example, an
offline opportunity for a new customer can require customer creation, contact
creation, primary-contact assignment, and then opportunity creation. Each queued
function reads the preceding step's **persisted** Acumatica ID when it runs. Do not
use an earlier queued action's immediate output to build a later request, and never
send a temporary local customer ID to Acumatica as a remote relationship key.

Stop dependent commands when a create fails or its outcome is uncertain. Reconcile
that create before retrying it so a lost response cannot produce a duplicate. Keep
the same local customer and contact IDs across reopening and retry; expose the
blocked step and its repair path in sync status.

## Command Queue Retry

Determine whether the runtime retained, retried or removed a failed command.
Recover only the authorized document and dependency chain. A retry of a retained
command and a fresh dispatch can run different guard branches. Verify both.
Never run application and provider retry loops for the same write.

For native actions that create linked records asynchronously, persist intent and the
pre-action identity/revision snapshot before sending. Store the returned status URL
and local-to-remote mapping durably. A 202 acknowledges acceptance, not completion:
poll the documented status resource with bounded attempts and resume after restart.
Only forward authentication to a validated status URL under the configured endpoint.

## Session release

Follow [session and licence discipline](acumatica-discovery.md#session-and-licence-discipline).
For session-consuming mobile REST calls, reuse the connection and release at
the end of the batch. A sequential synchronous flow can release in the final
step with failure handling. If submission only enqueues work, release after
actual execution, including work resumed after reconnect. Use the runtime's
supported completion or error path.

- Scope cleanup to the connection that actually made the requests. A single
  independent call can be its own batch. Work dispatched later must have its
  own release path. Do not block unrelated pending offline work on logout.
- Exclude logout itself, local checklist writes, UI events, skipped operations
  and stateless reads. Avoid triggering cleanup on every table change. An
  old success marker cannot authorize another logout.
- Test offline entry, a burst of checkbox changes, reconnect, failed requests
  and a second batch. Expect zero logouts for local-only edits. Verify release
  with the instance session monitor when available. HTTP success alone cannot
  prove the intended session was released.

## Reconciling a create

An unseen child number, a primary flag or a missing lookup result alone
is insufficient. Require an unambiguous parent relationship and a matching
pre-action snapshot or a server-supported correlation key. Preserve later edits.
If the outcome is still uncertain, block dependent work for repair.
See [Acumatica writes](acumatica-writes.md).

For operations where a lost success response could create duplicates, run an
idempotency or "find existing remote record" preflight before retrying the create. If
the remote record already exists, reconcile local state and mark the command succeeded
instead of creating a duplicate. The generic retry policy by outcome, claim pattern and
test matrix are in the `jigx` skill, `references/writes-and-duplicates.md`.

## Error UX And Repair

Acumatica may return useful details inside 400/500 response bodies. Parse and store:

- a short user message
- the target entity or line when available
- a safe error code and correlation ID for support
- a repair hint or nearest screen route

The app should stop dependent sync work after an error and take the user to the
nearest screen where the local data can be fixed. Retrying should use the corrected
local rows and rebuild the payload just in time.

Network errors should be user friendly. For a known unsent request offer the existing retry
path. If the server might have committed the write, show it as unconfirmed
and follow [reconciliation](acumatica-writes.md#choose-the-recovery-path).

## Send Feedback

Before an explicit Price or Sync action that changes Acumatica, explain which saved
record, related rows, and attachments it will send, and whether Acumatica will update
pricing. Ask for confirmation using the action's verb. Match the description to the
actual queued work and keep the Core Jigx confirmation guidance for other effects.

REST execute-action `onSuccess` confirms local queue acceptance, not server success.
Show a remote save only after persisting the matching final response.
For linked documents track parent and child results separately. A confirmed parent can still have a
failed child or pending file. Retire only errors for the resolved attempt.
See the generic `offline-sync.md` for queue diagnostics.

## Direct Submit Flow

Some apps intentionally use a direct "Send to Acumatica" action rather than background
sync. In that case:

- keep regular editing local-first
- guard submit with business readiness checks
- verify the PDF or generated artifacts are current
- warn and offer regenerate if artifacts are stale
- write a submission status row after successful send
- preserve retry information for failed calls

Only one quote/order should be marked as the active order when the business requires
single-order submission. If the selected quote is not active, ask whether to make it
active, update sibling quotes, then submit.

## Validation Checklist

For the default `Remote` pattern, inspect generated YAML and confirm the following. For existing apps verify the equivalent guarantees under their own markers.

- the local create/edit form saves to the same entity table used by inbound sync
- new rows stay `Remote: "new"` until acknowledged and edited synced rows set
  `Remote: "dirty"`
- the pending selector handles existing markers and missing fields safely
- inbound sync uses `upsert-merge` for local-first tables that can contain unsynced rows
- only the matching confirmed revision becomes `Remote: "remote"`
- datasource SQL declares every table it references under `entities`
