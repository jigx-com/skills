# Jigx Core SDK Recipe Index

Use this index to load the smallest reference needed for the task.

| Task | Read |
| --- | --- |
| Create or reorganize an app | `app-architecture.md` |
| Coalesce edits, order actions, handle retries, uncertain outcomes or reconnect | `offline-sync.md` |
| Build typed requests, page results, evaluate guards or handle errors | `rest-execution.md` |
| Add local tables, startup hydration, SQL, search, refresh, indexes or diagnose timeouts | `datasources.md` |
| Build forms, save actions, queued local saves, dirty state, required fields, copy flows | `forms-state-navigation.md` |
| Add tabs, sections, list items, header actions, bottom actions, swipe actions | `tabs-sections-lists.md` |
| Add photos, signatures, local files, HTML/PDF generation, JS functions | `media-pdf-javascript.md` |
| Work with JSONata, validation, dropdowns, formatting, icons | `jsonata-validation-formatting.md` |
| New solutions, form/sync changes, and prepublish verification | `runtime-verification.md` |

## Skill Boundary

This skill is generic. It may mention "remote systems", but it must not encode
Acumatica endpoint rules, `.value` wrapper rules, `acuerp`, OData syntax, or Acumatica
file-upload paths. Use the `jigx-acumatica` skill for those.
