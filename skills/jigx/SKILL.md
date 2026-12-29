---
name: jigx
description: Use when building or modifying Jigx Core SDK or existing YAML solutions, including screens, forms, datasources, tabs, navigation, offline sync, command queues, REST transforms, SQLite performance, local and Dynamic Data, media, PDFs, JavaScript functions, validation, icons, and build/deploy workflows. This skill is generic and should be used before writing Jigx app code.
---

# Jigx solutions

Use this skill before writing or changing Jigx app code. Read only the reference files
needed for the task.

## Workflow

1. Identify the affected user journey, target runtime and data owner. For Acumatica
   screens, also use `jigx-acumatica` before choosing fields, lookups, sync or actions.
   It handles release-specific screen discovery when the optional KB is available.
2. Read `references/recipe-index.md`, then the specific reference file for that area.
3. Persist accepted edits locally first. Preserve the app's explicit submit
   or automatic sync behavior. Resume only authorized work.
4. Use stable local IDs for parent-child flows. Generate the parent ID before opening
   child screens and pass it through inputs.
5. Follow the project's source of truth. For SDK projects inspect generated YAML.
   For hand-written YAML inspect the built package. Preserve supported runtime
   versions and existing queued work.
6. For queued writes, review dispatch and request construction together.
   For offline startup, identify the required data before choosing what to defer.
7. For a new solution or changed form/sync/submit journey, read
   `references/runtime-verification.md` before implementation. Run its generated
   checker before publishing and verify the affected target-app journey. Compilation
   alone does not establish working behavior.
8. For inbound sync, read `references/sync-orchestration.md`. For duplicate
   prevention or remote writes, read `references/writes-and-duplicates.md`.
   For measured performance work, use `jigx-performance` when installed.

## Reference Map

- [Offline sync](references/offline-sync.md) covers claim ownership, edit ordering and recovery.
- [REST execution](references/rest-execution.md) covers serialization, pagination and guards.
- `references/recipe-index.md` - when to read each reference.
- `references/app-architecture.md` - project layout, constants, build/deploy order.
- `references/datasources.md` - local tables, Dynamic Data providers and prefetch,
  SQL, JSON extraction, search, refresh.
- `references/forms-state-navigation.md` - forms, save actions, dirty state, inputs,
  parent-child IDs, copy flows.
- `references/tabs-sections-lists.md` - tabbed workspaces, sections, list items,
  swipe actions, action placement, bottom action visibility, confirmations.
- `references/media-pdf-javascript.md` - media fields, file paths, HTML/PDF generation,
  scripts, share/regenerate flows.
- `references/jsonata-validation-formatting.md` - JSONata, validation, formatting,
  dropdowns, icons, and field conventions.
- `references/runtime-verification.md` - generated checks, device journeys, debug
  evidence, production log audit and verification claims.
- `references/sync-orchestration.md` - context gate, sync tiers, delta and interval
  refresh, idempotent initialisation, 404 endpoints, scoped recovery.
- `references/writes-and-duplicates.md` - stable ids, idempotency keys, queue claims,
  retry policy by outcome, double-tap guards, runtime replay, stable read ids.

## Guardrails

- Do not hardcode secrets, tokens, org IDs, or customer-specific credentials.
- Keep network requests out of the local save transaction. Preserve intentional direct-submit flows.
- Keep read refresh separate from write authorization. A reconnect may resume
  previously authorized work.
- Do not store device-local file paths as if they are portable across devices.
- Do not use jig state as a substitute for stable screen inputs when saving parent or
  child records.
- Do not assume generated YAML matches intent. Inspect it when behavior is unclear.
- Give retries one owner. Retry only a proven rejection or a replay-safe operation.
  Reconcile a possible commit before sending another create. A 202 is pending.
- Do not generate a record id inside a save or submit action, or from `$random()` in an
  `initialValue`.
- Do not bind a `jig.list` to a datasource without a unique `id`, or a long data list to
  `component.list`.
- Do not set `rewriteQuery: false` on a query that still uses `'$.field'` shorthand.
- Do not put solution state in a global datasource's `queryParameters`.
- Do not run a sync without validating the context it filters on.
