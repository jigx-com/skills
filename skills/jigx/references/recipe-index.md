# Jigx Core SDK Recipe Index

Use this index to load the smallest reference needed for the task.

| Task | Read |
| --- | --- |
| Coalesce edits, order actions, handle retries, uncertain outcomes or reconnect | `offline-sync.md` |
| Build typed requests, page results, evaluate guards or handle errors | `rest-execution.md` |
| Create or reorganize an app | `app-architecture.md` |
| Add local tables, Dynamic Data, SQL datasources, search, or refresh behavior | `datasources.md` |
| Build forms, save actions, queued local saves, dirty state, required fields, copy flows | `forms-state-navigation.md` |
| Add tabs, sections, list items, action placement, confirmations, bottom actions, swipe actions | `tabs-sections-lists.md` |
| Add photos, signatures, local files, HTML/PDF generation, JS functions | `media-pdf-javascript.md` |
| Work with JSONata, validation, dropdowns, formatting, icons | `jsonata-validation-formatting.md` |
| New solutions, form/sync changes, prepublish verification, production logs | `runtime-verification.md` |
| Slow screens, large lists, queries, indexes, state/expression cost, timing a change | the `jigx-performance` skill |
| Startup and inbound sync design, delta, refresh intervals, context gates | `sync-orchestration.md` |
| Creates/updates, retries, idempotency, double taps, duplicate records | `writes-and-duplicates.md` |

## Core Principles

- Save locally first. The app should be usable offline wherever the business flow
  allows it.
- Keep read refresh separate from authorization to send. Reconnect can resume authorized work.
- Generate stable IDs at navigation boundaries and pass them as inputs.
- Use datasources as the source of truth for rendered lists.
- Include the entity being changed under the datasource `entities` list so refreshes
  happen after local saves.
- Keep user-visible completion state separate from sync or remote state.
- Use explicit actions for generated artifacts and manual submissions. Preserve intentional auto-sync.
- After changing a recipe-sensitive pattern, inspect generated YAML.
- Shape data in SQL, list with `jig.list`, and keep each screen and startup light.
- Reconcile uncertain writes or use the endpoint’s documented idempotent replay contract.

## Skill Boundary

This skill is generic. It may mention "remote systems", but it must not encode
Acumatica endpoint rules, `.value` wrapper rules, `acuerp`, OData syntax, or Acumatica
file-upload paths. Use the `jigx-acumatica` skill for those.
