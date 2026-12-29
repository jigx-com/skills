---
name: jigx-acumatica
description: Use when building Jigx apps that integrate with Acumatica ERP, including screen design, local knowledge base discovery, probing an instance, running a read-only probe of a customer's test environment to list what its admin must change (endpoints, entities, fields, generic inquiries, access rights per company), using SOAP/UI probes to understand screens, choosing between generic inquiries and contract REST for mobile, reading a screen's built-in logic and reconciling it with the customer's instance, selector and cascade rules, on-demand and delta reads, custom endpoint creation, REST and OData functions, Acumatica config values, acuerp access tokens, .value payload wrappers, lookup sync, expand selection, local-first sync, command queue retry, file uploads, PDF attachment, and service order submission.
---

# Jigx Acumatica

Use [the recipe index](references/recipe-index.md) to select the relevant
integration references. The generic `jigx` skill owns local storage, queue
execution, REST serialization, UI and performance. Apply both for mobile writes.

## Workflow

1. Read `references/recipe-index.md`.
2. For a new integration, read `references/acumatica-discovery.md` first: find the
   customer's release from the build. Use Generic Inquiries/OData for bulk
   lists. Limit REST to addressed reads, writes, files and supported actions.
   Use workflow actions for transitions. Release licensed sessions after work
   finishes, including errors. Reserve SOAP/UI for agent-side discovery and
   Acumatica configuration. Jigx mobile uses GI/OData, contract REST, or an
   explicitly provided server-side bridge.
3. To check a customer's instance against what a solution needs, or to list what the
   customer's admin must change, read `references/acumatica-probe.md`. The owner runs
   `scripts/probe/probe.mjs` with their own credentials; the agent drafts the manifest
   and reads the report.
4. Before designing or changing a screen's form, selector, sync, write or workflow,
   follow [screen discovery](references/acumatica-screen-logic.md) automatically.
   Look for `acumatica_kb_status` and `describe_acumatica_screen` even if the user
   never mentions the KB. Use the actual release. If the KB is unavailable, use
   authorized instance evidence and flag what remains unknown.
5. Confirm whether the task is inbound lookup sync, local-first outbound sync, direct
   submit, file upload, or retry/error handling. For any offline/batch create or
   update, read `references/acumatica-sync.md` before designing tables or actions.
6. Route bulk reads to GI/OData and addressed document operations to contract REST.
7. Confirm required `$expand` values before implementing lookups that need nested data.
8. Keep Acumatica config casing exact: `acumaticaURL` and `acumaticaOdataURL`.
9. Use `accessToken` with type/value `acuerp`; do not hardcode access tokens.
10. Preserve local-first behavior unless the app explicitly uses direct submit.
11. For every selector and every write, read `references/acumatica-selectors-and-cascades.md`
    and `references/integration-verification.md`. Resolve runtime-only selectors on
    the instance, round-trip lookup values through the writable endpoint, and run
    the hardening gauntlet before calling a write done.
12. Declare every list read per `references/acumatica-reads-and-sync-contract.md`:
    inquiry-backed, delta by a modified field, row identity for join rows, and a
    required parameter for any read that needs an address or a parent.

## Reference Map

- [Acumatica writes](references/acumatica-writes.md) covers detail notes, guarded
  actions and reconciliation. Pair it with the generic Jigx offline sync and
  REST execution references when building queued requests.
- `references/recipe-index.md` - when to read each Acumatica reference.
- `references/acumatica-discovery.md` - probing an instance, SOAP/UI probe boundaries
  for Jigx mobile, channel selection, release from build, session and licence
  discipline, reading Acumatica errors.
- `references/acumatica-probe.md` - the read-only probe of a customer's test
  environment: hard rules, workflow, scripts, admin list.
- `references/acumatica-probe-manifest.md` - the probe manifest format.
- `references/acumatica-probe-results.md` - what each probe result means and who acts.
- `references/acumatica-screen-logic.md` - what the screen knowledge base carries,
  the release rule, reconciling with the live instance, provenance, what it cannot know.
- `references/acumatica-selectors-and-cascades.md` - the stored-column contract,
  owner selectors and `ContactID`, finding cascades, diagnosing a rejected value,
  round-trip proof, the hardening gauntlet, value semantics, workflow actions.
- `references/acumatica-reads-and-sync-contract.md` - inquiries for lists, creating
  an inquiry, delta sync and checkpoints, addressed and parent-driven reads, row
  identity, the row cap.
- `references/acumatica-endpoints-and-files.md` - contract REST as fallback, detail
  collections, creating a missing endpoint, attaching files to a record.
- `references/acumatica-rest.md` - REST functions, parameters, payloads, errors.
- `references/acumatica-sync.md` - local-first sync, Remote states, command queue,
  dependent creates, stable local/remote IDs, retry.
- `references/acumatica-lookups-expands.md` - lookup sync, OData/REST differences,
  `$expand`, force sync, dropdown fields.
- `references/acumatica-files-submit.md` - file uploads and binary readback, PDF
  attachments, service order submit patterns.

- `references/integration-verification.md` - test app-populated data through the
  generated request, authorized live writes and remote readback.

## Guardrails

- Never run the Acumatica probe with credentials yourself, look for credentials, or
  add writes to it. Only login and logout use POST. The owner runs it locally.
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
