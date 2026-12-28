---
name: jigx-acumatica
description: Use with jigx for Acumatica ERP integrations, including screen discovery, SOAP/UI probes, Generic Inquiries, OData, contract REST, detail notes, sessions, guarded actions, queued writes, file attachments and recovery.
---

# Jigx Acumatica

Use [the recipe index](references/recipe-index.md) to select the relevant
integration references. The generic `jigx` skill owns local storage, queue
execution, REST serialization, UI and performance. Apply both for mobile writes.

## Workflow

1. For a new integration, use [discovery](references/acumatica-discovery.md).
   Confirm the release and connection. Keep agent-side probes separate from mobile.
2. For screen design, follow [screen logic](references/acumatica-screen-logic.md)
   with `jigx-acumatica-kb`. Reconcile with the actual instance. Treat unresolved
   custom fields as schema only. Check selectors and cascades before writing.
3. Choose the channel by operation. Use Generic Inquiry/OData for bulk lists,
   addressed contract REST for individual documents and writes, and the actual
   workflow action for a transition. Verify required expands and stored keys.
4. For queued work, read [Acumatica sync](references/acumatica-sync.md) and the
   generic `offline-sync.md` before changing tables, dispatch or retry logic.
   For detail changes and guards use [writes](references/acumatica-writes.md).
5. For selectors and writes apply [selector rules](references/acumatica-selectors-and-cascades.md)
   and [integration verification](references/integration-verification.md).
   Test the app-generated request against authorized records. Report unverified
   branches separately.

## Guardrails

- Never guess or default the Acumatica release. Derive it from the build or ask; a
  release the knowledge base does not cover is designed from the live schema, never
  from a neighbouring release.
- Never generate Jigx mobile code that executes SOAP, WSDL calls, or Acumatica SOAP
  sessions. Use SOAP/UI probes to understand and configure Acumatica, then implement
  the mobile integration with Generic Inquiries/OData, contract REST, files/actions,
  or an explicitly available server-side bridge.
- Never sync a large list through the screen API or contract REST. Lists go through
  a Generic Inquiry.
- Release licensed sessions at the end of actual work, including error paths.
- Never invent a dropdown's rows, an enum value, or a cascade. Reproduce the row
  source, harvest enum values from the instance, and prove a cascade with a read.
- Never ship a lookup that has not round-tripped against the writable endpoint.
- Never feed a per-user field from a global sync of its table.
- Never write workflow status as a field; move it with the screen's action.
- Never treat a rejected selector value as bad data before checking the stored column
  and the population.
- Never publish a customization package without naming the environment and getting
  explicit agreement; validate first, test before production.
- Never hardcode Acumatica access tokens.
- Never change `acumaticaURL` or `acumaticaOdataURL` casing.
- Never assume nested fields are present without `$expand`.
- Never send Jigx internal fields to Acumatica.
- Preserve local drafts and the identity of unconfirmed writes. Build queued
  bodies at dispatch from scoped local data. Apply results only to the matching
  attempt. Follow the existing tracking convention or use the sync reference.
- Never overwrite local IDs in child records without replacing queued references when
  the queue still contains temporary IDs.
