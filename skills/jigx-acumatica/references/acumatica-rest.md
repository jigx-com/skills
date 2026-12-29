# Acumatica REST

## Standard REST Function Rules

- Use `DATA_PROVIDER_REST`.
- Use `useLocalCall: true`.
- Use PUT for create/update unless the endpoint explicitly requires another method.
- Compose the URL from the actual config contract. For a full absolute endpoint
  without a trailing slash, use `{acumaticaURL}/EntityName`; do not blindly prepend
  `https://`. Verify the resolved URL and slash handling before the request.
- Use `accessToken` header parameter with `type: acuerp` and `value: acuerp`.
- Pass `$expand` as an optional query parameter when nested response data is needed.

Example parameter conventions:

```yaml
parameters:
  accessToken:
    location: header
    required: true
    type: acuerp
    value: acuerp
  acumaticaURL:
    location: path
    required: true
    type: string
  $expand:
    location: query
    required: false
    type: string
```

## Config Datasource

Use a global datasource that selects the config row:

```text
=@ctx.datasources.data-select-config.data.acumaticaURL
```

Do not hardcode URL values in actions or functions.

Resolve app/screen datasource expressions in the calling action's `parameters`.
REST functions run in an isolated context without the screen's `@ctx.datasources`;
do not put a datasource expression in a function parameter's default `value`.
Declare URL parameters as required strings, pass their evaluated values from each
caller (including batch/retry actions), and forward the OData URL explicitly into
nested guard functions. Match the datasource's SQL result shape: projected columns
are direct fields; use `.data` only when the query selects a `data` object.

## Payload Shape

Acumatica REST fields are usually wrapped:

```json
{
  "CustomerID": { "value": "ABC" },
  "CustomerName": { "value": "ABC Customer" }
}
```

Strip Jigx-only fields before sending:

- local UI state
- completion state
- PDF stale flags unless Acumatica explicitly has that field
- sync metadata such as `Remote`
- local-only file URLs

For new records, strip fields Acumatica assigns when required by the endpoint. For
updates, include the remote `id` or key fields needed to identify the record.

Prefer one PUT containing a document header and its writable nested detail collections
when the endpoint supports them. A new document does not need a separate header-only
save just to obtain the ID for those nested rows; Acumatica associates them and returns
their identities. `$expand` selects nested **response** data; it does not create the
relationship. On update, use returned child IDs, omit IDs for new children, and use
explicit `{id, delete: true}` rows for deletion where supported. Omission is not deletion.

This combines one document, not an opportunity and all its linked quotes. Resolve the
saved parent's key before creating a separate linked document. Keep native creation
and workflow actions separate when the screen's KB requires their side effects; a
first quote inheriting opportunity lines is a known example. Confirm endpoint mapping,
payload size and actual create/update behavior before collapsing an existing queue.
See [Acumatica 24R2: Create a Record](https://help-2024r2.acumatica.com/Wiki/ShowWiki.aspx?pageid=9d966d50-a0a1-4456-a9ff-1cc2159d48d4).

## Building writes

Apply [Detail writes and reconciliation](acumatica-writes.md) when editing lines,
handling lost responses or executing workflow actions. Use the generic `jigx`
reference `rest-execution.md` for dispatch-time queries, serialization, parameters,
pagination and guard evaluation. Preserve existing parameter names on upgrades.
For nested calls forward the actual connection and tenant context.

## Error Handlers

Every Acumatica REST function should have standard handlers for:

- authentication
- permission denied
- validation errors
- not found
- timeout
- throttling
- empty or malformed response
- server unavailable

Errors must be visible to the user through a retry/error surface or command queue
status. Do not let failed submit actions disappear silently.
Distinguish request-generation errors, server rejections and local persistence failures
after HTTP success; missing HTTP status alone does not prove a network failure. Render
an allowlisted message and correlation ID, never raw exception contexts or request
headers, which may contain authentication secrets.

For Acumatica validation or server errors, parse the response body instead of showing a
raw status code. Store both:

- a concise user-facing message and repair hint
- redacted diagnostic fields for support, excluding credentials and raw payloads

For network failures preserve the draft and distinguish unsent from unconfirmed writes.
Do not continue draining dependent commands after a failed write.
