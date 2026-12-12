# 0012. Large uploads go straight to S3 in parts

## Status

Proposed, 2026-12-12.

## Context

Today every upload is one `multipart/form-data` POST: browser, Next.js proxy, gateway, Blob_storage, S3. Blob_storage reads the whole file into memory, hashes it and writes it to S3 in one call. That sets the ceiling:

- `MAX_UPLOAD_BYTES` is 25 MB, and raising it costs Blob_storage memory on every upload.
- Next.js's proxy accepts at most 30 MB, and the gateway 100 MB.
- A dropped connection means starting over, and the browser shows no progress.

We want files up to 5 GiB, with progress and resume, without the bytes passing through our services. Since Blob_storage PR 42, an upload writes the file record and a `file.uploaded` outbox row in one Postgres transaction, and a relay publishes the event to Kafka. A checksum consumer that re-hashes stored files and sets a file `status` (`processing`, `ready`, `rejected`) is built but not yet merged.

## Decision

Files over `MAX_UPLOAD_BYTES` (25 MB by default) go from the browser straight to S3 as an S3 multipart upload, using presigned URLs that Blob_storage hands out. Smaller files keep the form POST. Initiate refuses a file at or under `MAX_UPLOAD_BYTES` with 400 and returns the limit, and the frontend takes its cutoff from that answer. The form POST only works below the Next.js and gateway limits (30 MB and 100 MB), so `MAX_UPLOAD_BYTES` must stay under about 29 MiB, leaving room for the form envelope.

This is a deliberate exception to [ADR 0001](0001-same-origin-api-proxy.md): the browser sends upload bytes cross-origin to S3. Downloads already go to S3 as plain navigations, but upload PUTs are scripted requests, so the bucket's CORS rule must list every origin the app is opened at (ADR 0001 supports `localhost`, `127.0.0.1`, `0.0.0.0` and LAN addresses). Production lists its real origins; local development may allow more, but never `*`.

Blob_storage gets six routes, reached through the gateway at `/api/blob/uploads` and checked against the access token like the others:

| Step | Route | What happens |
| --- | --- | --- |
| Initiate | `POST /uploads` with `{ name, size, type, sha256 }` | Checks the size (413 over `MAX_MULTIPART_BYTES`), starts the S3 upload under `fileKey(owner, id)` with the same encoded `attachment` disposition as `POST /upload`, stores a row in a new `uploads` table, returns the upload `{ id, fileId, partSize, partCount, expiresAt, … }` |
| Presign | `POST /uploads/:id/parts` with `{ partNumbers }` | Up to 100 presigned part URLs, each valid for 15 minutes and signed with that part's exact `Content-Length`; part numbers must be within `1..partCount` |
| List open | `GET /uploads` | The caller's open uploads, with name, size, SHA-256 and expiry, so any device can resume one |
| Resume | `GET /uploads/:id/parts` | The parts S3 already holds, with their ETags |
| Complete | `POST /uploads/:id/complete` (no body) | Blob_storage takes the part list from S3 itself (409 with up to 100 of the missing part numbers if any are absent), S3 joins the parts; Blob_storage checks the size, then inserts the record (status `processing`) and the `file.uploaded` outbox row in one transaction. The same transaction marks the `uploads` row completed, so a retry returns the existing record with 200 and writes nothing; if S3 joined the parts but the transaction failed, a retry finds the object and resumes at the size check. |
| Abort | `DELETE /uploads/:id` | Aborts the S3 upload and frees its parts |

Initiate validates its input, since all of it comes from the client: `sha256` must match `^[0-9a-f]{64}$` and `name` is at most 255 characters (else 400), and a `type` that doesn't match `^[\w.+-]+/[\w.+-]+$` becomes `application/octet-stream`.

Every `:id` route answers 404 unless the `uploads` row belongs to the caller, so an upload id alone grants nothing. Complete and the sweeper lock the `uploads` row, so an expired upload answers 410 and a completed one is never aborted. If the joined object's size differs from the one given at initiate, Complete deletes it and answers 422, and no record is written.

The browser hashes the file with SHA-256 incrementally in 16 MiB steps on the main thread (a Web Worker is left for later), sends the digest at initiate, asks for part URLs 16 at a time, then PUTs the parts to S3, four at a time, reporting progress. To resume after a reload or on another device, the browser asks `GET /uploads` for the caller's open uploads, matches the picked file by name, size and SHA-256, and sends only the missing parts. Matching means hashing the file again first, which takes a while for the largest files. The checksum consumer re-reads the joined object and marks the file `ready` or `rejected`, so it becomes the integrity check for these uploads. As with form uploads once the checksum consumer is merged, a `rejected` file can't be downloaded (409); a `processing` one can, as today.

Abandoned uploads expire after 24 hours: a sweeper in Blob_storage aborts them, and an S3 lifecycle rule aborting incomplete multipart uploads after 2 days is the backstop. `DELETE /files` first locks and aborts the caller's open uploads, so an in-flight Complete gets 410 and no record appears after erasure, then deletes all of the caller's `uploads` rows. Completed rows are deleted with their file, so no name or digest outlives it.

Limits: 5 GiB per file (`MAX_MULTIPART_BYTES`), 16 MiB parts (S3 allows 10,000, so the size grows only if the limit passes about 156 GiB), 5 open uploads per user.

## Consequences

Good:

- File size is no longer bound by service memory or proxy limits, and the bytes skip the proxy, gateway and Blob_storage.
- Uploads show progress and survive a dropped connection, a reload or a switch to another device.
- Completion feeds the same outbox, relay and consumers as a form upload, so nothing downstream changes.

Bad:

- Blob_storage depends on `@aws-sdk/client-s3` and `@aws-sdk/s3-request-presigner`, because Bun's S3 client can't start, presign or complete multipart uploads.
- The bucket needs a CORS rule allowing `PUT` from the app's origins and exposing `ETag`, plus the lifecycle rule. Both live outside the services.
- The SHA-256 comes from the browser, so until the checksum consumer runs, the recorded digest is only a claim. This ADR therefore needs the checksum consumer and the `status` column merged first, and the consumer changed to hash the S3 stream instead of loading the file into memory.
- The AWS SDK presigner needs its own client, configured with the same browser-facing S3 endpoint the download links use.
- Hashing happens before Initiate, so a 5 GiB file waits for a full hash before any bytes are sent. Sending the digest at Complete instead is an option to revisit.
- There is still no total storage quota per user; the 25 MB file limit used to keep that small by accident.
- Two upload paths to test and document.

## Alternatives considered

- **Raise `MAX_UPLOAD_BYTES` and the proxy limits**: simplest, but every large upload is held in Blob_storage's memory and a dropped connection still restarts it.
- **Stream the form POST through Blob_storage to S3**: fixes memory, but the bytes still cross three services, and there is no resume.
- **tus resumable uploads**: a standard protocol, but needs a tus server in front of S3 and still moves the bytes through our side.
- **One presigned PUT per file**: no part logic, but no resume and no per-part retry.
