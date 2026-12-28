# Acumatica Files, PDFs, And Submit

## Select the upload owner

The queue below describes direct contract REST uploads. If the project already
uses Jigx Dynamic Files and a server-side relay, follow the generic
`media-pdf-javascript.md` guidance. Do not add a parallel REST upload. Verify
the relay's receipt against the intended Acumatica record and file version.

## File Upload URL

Acumatica file uploads usually use a `files/...` endpoint, not the entity endpoint.
The URL includes the entity screen path and the remote parent record ID or NoteID.

Example for an absolute endpoint base without a trailing slash:

```text
{acumaticaURL}/files/PX.Objects.FS.ServiceOrderEntry/ServiceOrderRecords/{recordId}/{filename}
```

Confirm the path from:

- Swagger if it includes file links
- an actual entity response `_links`
- a known Acumatica upload URL for that entity

Ask for the full upload URL when the path cannot be derived safely.

## Upload Function Rules

- method: PUT
- `accessToken`: header, `type: acuerp`, `value: acuerp`
- `acumaticaURL`: path
- `recordId`: path, remote Acumatica `id` or `NoteID`
- `filename`: path
- `file`: body
- conversion: `local-uri` to `buffer`

Example conversion:

```yaml
conversions:
  - property: file
    from: local-uri
    to: buffer
```

## Parent Then Files

Files require the remote parent ID. For locally created parents:

1. save parent locally with temporary ID
2. sync/create parent in Acumatica
3. resolve the remote ID or NoteID for the file row while preserving its local parent link
4. release file queue rows that were waiting for the parent
5. map over file rows and upload one by one

For direct, single-file PUTs confirm the runtime's concurrency and ordering.
Mapping rows does not itself prove serial execution. Reuse the existing file
queue when present. Map its states to the following examples.

- `notStarted` for uploadable files
- `waitingParent` or `parentTmpId` while the parent or child still has a local ID
- `uploading` while an upload call is active
- `failed` for user-visible retry
- `succeeded` when the upload is confirmed

Release only files whose required parent and child keys are confirmed.
Match the upload to the correct operation, parent, file and attempt before
adopting a success receipt. A generic successful sync or reused filename is
insufficient. Preserve the local file when the outcome is unknown.

## PDF Attachment

When attaching generated PDFs:

- verify PDF exists on the current device
- regenerate if missing or stale
- save the new local PDF path
- upload after the service order exists remotely
- retry through the existing upload owner after checking for prior delivery

Do not treat a PDF path saved on another device as valid.

## Service Order Lines

When converting configured items into service order detail lines:

- each configured door becomes its own line
- each configured opener becomes its own line
- generated internal configuration code can go into the detail note field when required
- keep item code mapping explicit and centralized
- keep price, tax, and total per line item, then roll up to quote total

Do not send internal-only generated codes to user-facing PDF output unless the business
explicitly wants them shown.
