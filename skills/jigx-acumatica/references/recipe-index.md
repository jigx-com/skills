# Jigx Acumatica Recipe Index

| Task | Read |
| --- | --- |
| Start a new integration, choose GI/OData versus REST, understand SOAP/UI probe boundaries, find the release, or read an Acumatica error | `acumatica-discovery.md` |
| Check a customer's test instance against what a solution needs; list what its admin must change | `acumatica-probe.md`, then `acumatica-probe-manifest.md` and `acumatica-probe-results.md` |
| Design a form, lookup, save, or action on a screen; reconcile with the customer's instance | `acumatica-screen-logic.md` |
| Feed a selector, find or prove a cascade, diagnose a rejected value, harden a write, handle time, duration, equipment, or workflow values | `acumatica-selectors-and-cascades.md` |
| Declare a list read: inquiry, delta checkpoints, row identity, on-demand or parent-driven parameters, the row cap | `acumatica-reads-and-sync-contract.md` |
| Use contract REST, write detail lines, create a missing endpoint, attach a file to a record | `acumatica-endpoints-and-files.md` |
| Build REST PUT/GET functions or payloads | `acumatica-rest.md` |
| Implement local-first sync, dependent offline creates, queued writeback, dirty-aware refresh, `Remote` states, or retry failed calls | `acumatica-sync.md` |
| Sync lookup/reference data, choose REST/OData, use `$expand` | `acumatica-lookups-expands.md` |
| Upload files, verify binary attachments, attach PDFs, submit service orders | `acumatica-files-submit.md` |
| New integrations and app-equivalent live contract tests | `integration-verification.md` |
| Construct detail arrays, save line notes, reconcile uncertain writes or guard actions | `acumatica-writes.md` |
| Diagnose API sessions, logout frequency or licence errors | `acumatica-discovery.md` and `acumatica-sync.md` |

## Generic Dependency

Use the generic `jigx` skill for UI and local state. For queued work use its
`offline-sync.md` for dispatch, `rest-execution.md` for the provider contract
and `runtime-verification.md` for device tests. For SQLite tuning or startup
hydration use `datasources.md`.

Use `jigx-acumatica-kb` to query the screen knowledge base. `acumatica-screen-logic.md`
explains what its answer means and how far to trust it; it does not repeat how to call it.

These rules are package-agnostic. They describe the reads, lookups, writes, and actions
a solution performs against Acumatica, whether those land in a data package or in the
solution's own functions.

For offline-capable Acumatica work, read `acumatica-sync.md` before designing local
tables, queue rows, refresh actions, or REST functions.

## Case-Sensitive Config

For the standard configuration use these exact fields. Preserve an existing solution's parameter contract when it differs.

- REST base URL: `acumaticaURL`
- OData base URL: `acumaticaOdataURL`

The names must match config data, datasource projections, function path parameters,
and action parameters.
