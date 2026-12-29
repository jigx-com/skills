# Datasources

## Local Tables And Storage Ownership

Choose device-local or cloud-shared storage by ownership; offline capability alone
does not mean a draft belongs in a cloud-synchronized Dynamic Data table. Keep temporary
editing copies device-local. Use unprefixed local tables with DATA_PROVIDER_LOCAL for
device-only drafts. Treat `default/*` as Dynamic Data. A local operation on
such a table can still produce a cloud command. Inspect the actual provider
and generated operations before changing ownership. A typical table stores:

- `id` as the row key
- `data` as JSON
- business fields inside `data`
- user-visible status fields inside `data`
- remote/sync metadata only when the integration requires it

## Dynamic Data Provider And Offline Prefetch

A SQLite datasource that reads Jigx Dynamic Data must use the dynamic provider and
declare each `default/<table>` it queries as an entity. A local-provider datasource
reads device-local tables; naming a Dynamic Data table in its SQL does not make that
table synchronize. Keep externally owned transactional drafts in their chosen local
tables rather than moving them to Dynamic Data merely to support offline use.

A screen datasource starts Dynamic Data synchronization when first used; a global
datasource starts it on solution load. For small shared settings needed offline before
their screen is opened, prefetch the entities with a Dynamic Data `sync-entities`
action in the solution's `onLoad`. This runs when the solution is first loaded.
Use solution- or jig-level `onAppActivated` for work when the phone app returns from
background or inactive; it does not fire on initial launch. `onFocus` applies when a
jig receives focus through navigation. Verify the provider, entity names, and offline
rows on the target app.

## Local-First Transactional Tables

For offline-capable transactional work, use the same local table for inbound data and
local edits. Avoid switching between a local table and `default/<table>` for the same
transactional entity.

- Write user edits to the app's local entity table first.
- Keep Dynamic Data `default/<table>` names for surfaces that intentionally use the
  Dynamic Data provider.
- Add user-facing state such as draft/complete/error separately from sync state.
- Add sync metadata only when the integration needs it, for example `LocalDirty`,
  `SyncStatus`, `Remote`, timestamps, and last error fields.

Do not store remote request bodies in UI state or screen snapshots. Save normalized
local rows and let the outbound sync action re-query the latest local data.

## Select Shape

For list and dropdown datasources, project fields out of JSON so components can bind
to simple fields:

```sql
SELECT
  id,
  json_extract(data, '$.name') AS name,
  json_extract(data, '$.status') AS status,
  data
FROM [records]
ORDER BY json_extract(data, '$.name')
```

Use the projected field as the dropdown `value` when Jigx needs to match selected
items. If the value only exists inside raw JSON and is not selected as a field, selected
values may not display correctly.

## Binding And Dropdown Values

Screen SQLite query parameters use `@name`, with the corresponding name in
`queryParameters`. A SQL statement using `$name` may prepare successfully in SQLite
while failing the mobile binding contract; test binding through the generated
screen datasource, not just SQLite syntax.

For a dropdown, project the selection key as a top-level `value` with the same
primitive type as `initialValue`. Bind its item value to `@ctx.current.item.value`;
titles may still use `@ctx.current.item.data.Description`. Verify selection survives
closing/reopening and the dependent query receives the selected key.

## Search

Search dropdowns use the same pattern as lists:

```sql
SELECT id, json_extract(data, '$.name') AS name, data
FROM [records]
WHERE @searchText IS NULL
   OR json_extract(data, '$.name') LIKE '%' || @searchText || '%'
ORDER BY json_extract(data, '$.name'), id
LIMIT 50
```

For large sets, let users narrow the search or page through the remaining matches.
Keep the saved selection resolvable even if it falls outside the first page.
Sort dropdowns by the key users recognize, then by description when useful.

## Refresh After Save

If a datasource backs a list or gallery that should refresh after a save, include the
saved table under its `entities` configuration. This prevents timing issues where a
record is saved but not visible until a full screen reload.

## Refresh Boundaries

Keep read refresh and writeback separate.

- Solution `onLoad` may prefetch bounded Dynamic Data needed for offline use.
- Screen `onFocus` may run small read checks when the app intentionally shows
  "new data available" indicators.
- Pull-to-refresh or a refresh button may fetch latest read data, but should not drain
  outbound write queues unless the product explicitly defines that refresh as a submit
  action.
- A manual-submit workflow keeps Save local until the user submits. In an
  auto-sync workflow, Save can authorize dispatch after the local commit.
  Reconnect may resume authorized work. See [Offline sync](offline-sync.md).

When a remote read refresh can touch data the user edits locally, protect local rows:

```sql
WHERE COALESCE(json_extract(data, '$.LocalDirty'), 0) != 1
  AND COALESCE(json_extract(data, '$.SyncStatus'), '') NOT IN ('pending', 'failed')
  AND COALESCE(json_extract(data, '$.data_location'), '') NOT IN ('local', 'deleted')
```

If a remote change exists but local dirty rows block refresh, keep the change visible
to the user. Do not silently hide the indicator just because the safe refresh set is
empty.

## Parent-Child Queries

Project only the fields used by a list and load full records in their detail scope.
Function queries should read only dependencies used by that function; loading a
whole document cache into unrelated lookups increases parsing, rendering and debug
serialization work even when the HTTP request itself is small.

Use the parent ID passed through inputs:

```sql
SELECT id, data
FROM [childRecords]
WHERE json_extract(data, '$.parentId') = @parentId
ORDER BY json_extract(data, '$.createdAt')
```

Do not derive parent IDs from temporary jig state. Treat screen inputs as the contract.

## Replacing child partitions

`forRowsWithValues` is scalar equality, not an IN-list. An array of parent IDs is
passed to SQLite as one bound value and can fail on device. For several confirmed
parents, use scoped SQL with a JSON **string** parameter, for example:

```sql
DELETE FROM [children]
WHERE json_extract(data, '$.parentId') IN
  (SELECT value FROM json_each(@parentIds) WHERE type = 'text')
```

Then insert the mapped remote rows. Validate the complete response and mapping before
replacement; an interrupted replacement must be safely repeatable. Include only
parents whose local changes can be replaced, never unsent/dirty/deleted drafts or
unrelated partitions. Test zero, one and multiple IDs, empty remote child collections,
and retry using actual bound SQLite parameters. Do not teach a test harness to expand
arrays when the mobile runtime does not.

## File Paths

Device-local files are not portable across devices. Always guard preview and share
flows against missing files. A file path saved on iOS may not exist on Android, and a
file path saved before reinstall may no longer exist.

## First offline opening

Map every offline screen to its local prerequisites, including question sets,
lookup labels and the selected date range. A table declaration or a lazy screen
read does not prove rows were downloaded. Include required bounded reference
sets in an existing startup sync with the correct provider and permissions.
Check that the rows are present before claiming readiness. Distinguish missing
required data from a legitimate empty result. Never pass a required checklist
because zero questions were available. Use bundled icons for both states and
test before any online visit can warm an image cache.

## Measure a slow subscription

- Record the trigger, subscription count, time to first callback, SQL duration,
  result size and UI delay separately. A first-snapshot timeout can include
  scheduling, database contention or processing. Check whether a fallback starts
  while the original read is still active. Do not add polling or remove recovery
  on the strength of a timeout warning alone.
- Inspect high-frequency table writes and actual listener dependencies before
  indexing. Declare all read tables and remove unrelated subscriptions. Avoid
  decoding large payloads on every row when a cheap state predicate can narrow
  candidates. Verify the plan and timings on the target SQLite version.
- Use EXPLAIN QUERY PLAN with realistic bindings. Match expression indexes to
  the exact JSON paths, normalization, null defaults and collation. Consider a
  partial index when few rows are pending. Check malformed legacy JSON before
  indexing. Measure cold build, reads and write overhead with and without it.
- Reuse the existing index step after tables exist. Use CREATE INDEX IF NOT EXISTS
  and a versioned name for a changed definition. Skip missing tables, allow
  repair after partial installation and avoid DDL on repeated UI events.
- Compare old and new selectors on identical databases. Preserve aliases,
  types, scalar versus array shape, bindings, ordering, joins, empty results,
  dirty flags and retry thresholds. Include padded keys, missing fields, tied
  timestamps, large completed histories and competing claims.
