---
name: jigx
description: Use when building or modifying Jigx Core SDK or existing YAML solutions, including screens, forms, datasources, tabs, navigation, offline sync, command queues, REST transforms, SQLite performance, local and Dynamic Data, media, PDFs, JavaScript functions, validation, icons, and build/deploy workflows. This skill is generic and should be used before writing Jigx app code.
---

# Jigx solutions

Use this skill before writing or changing Jigx app code. Read only the reference files
needed for the task.

## Workflow

1. Identify the affected user journey, target runtime and data owner.
2. Read `references/recipe-index.md`, then the specific reference file for that area.
3. Persist accepted edits locally first. Preserve the app's explicit submit
   or automatic sync behavior. Resume only authorized work.
4. Use stable local IDs for parent-child flows. Generate the parent ID before opening
   child screens and pass it through inputs.
5. Follow the project's source of truth. For SDK projects inspect generated YAML.
   For hand-written YAML inspect the built package. Preserve supported runtime
   versions and existing queued work.
6. For offline saves or retries read [Offline sync](references/offline-sync.md).
   For HTTP bodies or guard behavior read [REST execution](references/rest-execution.md).
   For initial sync or performance read [Datasources](references/datasources.md).
7. For new solutions or changes to forms, sync or submit, use
   [Runtime verification](references/runtime-verification.md) before implementation.
   Run the checker before publishing and test the affected journey on the target app.

## Guardrails

- Do not hardcode secrets, tokens, org IDs, or customer-specific credentials.
- Keep network requests out of the local save transaction. Preserve intentional direct-submit flows.
- Keep read refresh separate from write authorization. A reconnect may resume
  previously authorized work.
- Do not store device-local file paths as if they are portable across devices.
- Do not use jig state as a substitute for stable screen inputs when saving parent or
  child records.
- Do not assume generated YAML matches intent. Inspect it when behavior is unclear.
