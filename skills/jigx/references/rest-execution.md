# REST execution in Jigx

## Follow the actual request

Inspect the generated function and the target runtime. Capture the evaluated
parameters, query results and final HTTP body in a sanitized fixture. A YAML
object, a JSON string, an encoded file and a JSONata sequence have different
wire representations.

1. Resolve screen-only inputs in the action. Pass stable keys to queued
   functions. Re-query committed local rows at execution. Scope by account,
   target and parent. Check that exactly one expected record is selected.
2. Keep identifiers and local metadata out of the HTTP body unless required by
   the endpoint. Construct a typed object from permitted fields. For JSON
   requests let the provider serialize it once. Parse stored JSON only when
   the query actually returns text. Do not interpolate user strings into JSON.
3. Distinguish absent, false, zero, null, empty string and deliberate clear.
   Omit unchanged or unavailable fields. Preserve legitimate false and zero.
   For patch-like updates compare against the acknowledged baseline using
   stable child IDs. Verify whether the endpoint instead requires replacement.
4. Test zero, one and many children. JSONata `$map` can produce no value or a
   singleton. When an optional list should be omitted if empty, merge
   `$count($rows) > 0 ? {"items": $append([], $rows)} : {}`. Check the final
   serialized types, quotes, backslashes, Unicode and newlines. A valid JSON
   document can still have the wrong shape.
5. Require positive evidence that a request ran and the intended operation
   succeeded. A false `when` can skip execution without reporting a failure.
   Do not clear pending work on a skipped request. See [Offline sync](offline-sync.md).

## Local REST Continuation

The mobile local REST provider shallow-merges the continuation into the function
configuration. A continuation `parameters` map therefore replaces the complete
parameter definition map. Include authentication, path and all query definitions
on every page, not just the offset. Test a second and third generated request,
including authentication, URL, filters, ordering and pagination.

Do not depend on screen datasource refresh timing for a filter whose identity was
just synchronized. Resolve authenticated identity in the request flow and validate
it before constructing an owner filter. Keep old cached records until the first
replacement response succeeds.

## Internal REST Function Parameters

Declare local-only IDs, filenames used by result operations, and forwarded config
as `params.output(name, { type: 'string', required: true })` when they are not part
of the HTTP request. The runtime keeps them in `@ctx.parameters` but excludes them
from request construction. Declaring such values as body parameters on a GET
causes request generation to fail unless there is an input transform. Do not add
a dummy GET body to work around this. PUT functions can retain their explicit
input transform, and actual upload file parameters remain in the body.

## Guard Script Context

The mobile guard evaluator omits `metadata.solutionId`, so solution JavaScript
helpers are unavailable in guard result/when/parameter expressions. Compute custom
validation in the called function's `output` (which has solution metadata), then
return a typed result such as `{records, allowed}`. Use native JSONata in the
outer guard and require `allowed = true` plus the expected records type. Keep
error handling fail-closed. Guard operation **records** have script metadata; their
conditions and configuration do not. [Runtime verification](runtime-verification.md) owns
the boundary table, including request URLs and SQL bindings.
Test the generated guard without registering solution functions, and test the
called output with its functions registered.

## Validation Must Stop the Request

Do not rely solely on throwing inside an input-transform helper. The mobile
expression evaluator can catch the error and return null; the REST provider may
then serialize `null` and send it, producing an unrelated server parsing error.
Validate locally before dispatch. If the workflow already needs a remote
preflight, its script-enabled output can validate and prepare the payload.
Return a typed result such as `{allowed, payload, validationMessage}`. Require
`allowed=true` and an object payload in the native guard before HTTP. The input
transform consumes that prepared payload. Keep local field-validation failures
separate from concurrency/recovered-create failures so they do not force a reload.
Test invalid selections on new and existing records and assert
that no write occurs and the draft remains editable.
