# Acumatica detail writes and reconciliation

Read [REST](acumatica-rest.md) for endpoint conventions and the generic Jigx
references on offline sync and REST execution for dispatch mechanics. Compare
the original YAML, generated function and actual request before simplifying a
legacy integration. Keep a regression case for each verified workaround.

## Construct the smallest valid document

1. Resolve the correct tenant, document type, document number and remote ID.
   Normalize documented padding at lookup boundaries on both old cached and
   incoming keys. Preserve leading zeros. Do not trim business text or assume
   case-insensitive identity. A matching number with a different remote ID
   needs reconciliation before reusing any child IDs.
2. Match each edited detail to the acknowledged baseline by its remote detail
   ID under that parent. Keep a local correlation key for new lines. Never use
   array order, the first labor line, inventory alone or a transient row ID
   from another session. A missing or ambiguous match is not a new line.
3. Project the endpoint's writable fields explicitly. Keep identity and control
   fields in their required shape. Wrap business values as the contract requires.
   Do not spread the expanded GET result into the PUT. Exclude local flags,
   temporary IDs, cached files and unchanged sibling notes.
4. For an existing line include only the changed fields plus required keys and
   proven dependencies. For a new line omit the temporary ID, include required
   fields and preserve a note entered before the first save. For a supported
   deletion send the persisted ID and delete flag. Discard a never-sent removed
   line locally. Do not infer deletion from an omitted collection.
5. Treat a missing note, an unloaded control and an intentional clear differently.
   Only send a clear when the user explicitly requested it and the endpoint's
   clearing semantics are known. Validate required notes against the same draft
   revision that will be sent.

### Example for a partial detail update

Suppose the validated local query returns a parent ID and existing lines with
unique, verified remote IDs and field-level change flags. A quantity becomes
zero on one line and a second receives a note. A third line was untouched.
For a contract accepting these names the input transform can be:

```yaml
inputTransform: |
  =(
    $doc := @ctx.queries.current;
    $rows := $map($doc.lines, function($line) {(
      $qty := $line.quantityChanged = true and $exists($line.quantity);
      $note := $line.noteChanged = true and $type($line.text) = "string"
        and $length($trim($line.text)) > 0;
      ($qty or $note) ? $merge([
        {"id": $line.remoteId},
        $qty ? {"EstimatedQuantity": {"value": $line.quantity}} : {},
        $note ? {"note": {"value": $line.text}} : {}
      ])
    )});
    $merge([{"id": $doc.remoteId},
      $count($rows) > 0 ? {"Details": $append([], $rows)} : {}])
  )
```

```json
{
  "id": "parent",
  "Details": [
    {"id": "a", "EstimatedQuantity": {"value": 0}},
    {"id": "b", "note": {"value": "Adjusted \"stop\"\nRetested"}}
  ]
}
```

This example assumes validated numeric quantities and nonblank note edits.
Reject invalid inputs before admission. Skip an ID-only write if no header or
detail changed. Test the singleton array and reordered inputs as well.

### Reproduce a note-only failure before changing the workaround

Some appointment mappings required a changing companion field on the same line
to persist a note. One verified mapping emitted a distinct wrapped `RefNbr` on
each changed, nonblank note in the outbound body only. The actual detail ID
still selected the row. The cached reference stayed untouched. Do not invent
this field on other endpoints or change a financial value to force an update.

Test note-only, quantity-only, both together, new line with note, reordered
siblings and two identical notes on different lines. Compare persisted IDs,
notes and quantities by line. Verify a successful status did not simply echo
the request. An old queued full document without a trustworthy baseline must
not replay ambiguous sibling text. Preserve it for review.

## Choose the recovery path

| Evidence | Action |
| --- | --- |
| Normal update with adequate response | Apply confirmed fields to the sent revision. Avoid an extra check-save-check cycle. |
| Lost response after a possible commit | Reconcile against the original attempt, including affected children. A retry-only guard (`onRetry`) may miss a fresh dispatch (`onInitial`). Persist uncertainty across restart and gate the check on that evidence. |
| Matching server result, newer local edits | Adopt returned identities and the older acknowledgment. Retain the newer edit for the next eligible save. |
| Different parent ID, missing detail or ambiguous match | Preserve the draft and stop dependent actions. Never retry with an arbitrary sibling ID or silently turn an update into a create. |
| Accepted asynchronous action | Persist the status reference. Follow the endpoint's bounded completion protocol. Do not repeat the action merely because it returned 202. |

For workflow actions, verify the actual endpoint action and state transition
against the release and customization. For example, editing a completed
appointment might require Edit instead of Reopen. Verify the resulting status.
Do not write the status field directly.

Use the guard's actual success, rejection and error semantics on the target
runtime. For a proven no-op, route through the same local acknowledgment and
dependency release as a successful action without issuing the POST. Test an
already-applied action, a conflicting state and a failed guard separately.
Keep normal prerequisite guards distinct from uncertain-write recovery.

Check whether the failure came from a guard read or the action itself. On
offline replay evaluate prerequisites at execution. A disabled Start action
with HTTP 500 can indicate a stale status. Advance only if the correct target
already satisfies the intended transition and required side effects are proven.
A failed guard, empty response or unrelated status must not count as success.
For a business rejection show the affected field or line and repair action.
Preserve later work. Do not swallow all 500s or retry a permanent rejection.
