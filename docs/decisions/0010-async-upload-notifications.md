# 0010. Asynchronous post-upload work and notifications

## Status

Proposed, 2026-12-08.

## Context

Uploads are fully synchronous today. `POST /upload` in Blob_storage reads the whole file into memory, hashes it, writes the bytes and then the JSON record to S3, and returns the record in the same request (see [File storage](../architecture/file-storage.md#upload)). Nothing happens after that. No other service learns that a file arrived, and the user only sees the result in the tab that sent it.

That's the right shape while an upload is "store the bytes and say so". It stops being right as soon as any of these show up:

- **Files over 25 MB.** `MAX_UPLOAD_BYTES` caps uploads at 25 MB partly because the whole body is buffered and hashed inside one request. Bigger files need multipart or presigned uploads straight to S3, and then Blob_storage only learns about the file after the request that sent it has ended.
- **Post-upload processing.** Virus scanning, thumbnails, previews, content-type sniffing or checksum verification take seconds or longer. Doing them inside `POST /upload` makes every upload as slow as the slowest step, and a failure in any of them fails the upload.
- **Notifications outside the tab.** "Your file is ready" or "your file was rejected by the scan" must reach the user after they've closed the tab or from another device, so it can't ride on the upload response.
- **Other services reacting.** Quotas, audit logs, search or sharing would each have to be called from Blob_storage's upload handler. That couples Blob_storage to every one of them and breaks the one-repo-per-service autonomy of [ADR 0008](0008-repo-per-service.md).

The goal of the system is that an uploaded file is visible at once, and everything else happens afterwards without holding up the user.

## Decision

When the first of those triggers is built, post-upload work moves behind a message broker. Until then uploads stay synchronous, and nothing in this ADR changes running code.

1. **Upload stays fast and visible.** `POST /upload` still writes the bytes and the record and returns the record. The file shows up in `GET /files` straight away, with a new `status` field (`stored`, then `ready` or `rejected`) that later steps update. That changes the `POST /upload` and `GET /files` responses, so Blob_storage's OpenAPI spec and the frontend change with it.
   For files sent straight to S3 (presigned or multipart uploads), the client calls a completion endpoint on Blob_storage afterwards, and that call writes the outbox entry and the record in the same order.
2. **Blob_storage publishes a `file.uploaded` event** carrying `{ eventId, fileId, ownerId, name, size, type, sha256, createdAt }` and the request's `X-Request-Id`. It's published through an **outbox**: the event is written to the outbox *before* the record, and a relay sends it to the broker and retries until the broker accepts it. If the record isn't there yet, the relay retries later; it drops the event only after a grace period well beyond the upload timeout (the exact window is for the follow-up ADR). S3 has no transaction across two writes, so this ordering is what makes a crash between "stored" and "published" delay the event rather than lose it. The exact guarantee depends on where the outbox lives, which the follow-up ADR decides. `name` is user input, so consumers treat it as untrusted before logging it or putting it into messages or headers.
3. **Consumers are separate services** that subscribe to the events they care about (a scanner, a thumbnailer, a notifier). Delivery is **at least once**, so every consumer is **idempotent**: it keys its work on `eventId` and treats a repeat as done. A message that keeps failing goes to a dead-letter queue instead of blocking the rest.
4. **Consumers report back with events**, such as `file.scanned` or `file.processed`. Blob_storage consumes those to update the record's `status`. No consumer writes to Blob_storage's bucket prefix directly.
5. **Notifications** are one more consumer. It turns events into messages for the user: a push to an open tab (Server-Sent Events with heartbeats through the gateway; WebSocket would need gateway changes, since the gateway strips the `Upgrade` header today) and, later, email or another out-of-tab channel.
6. **Tracing carries across the broker.** Every event carries the originating request id, and every consumer logs it, so one upload can be followed from the browser through each consumer in Loki ([ADR 0006](0006-json-logs-and-request-ids.md), [ADR 0007](0007-loki-instead-of-elk.md)).

Which broker to run (for example RabbitMQ, NATS JetStream or AWS SQS/SNS) is left to the ADR that builds the first consumer, picked by what that consumer needs locally and on AWS.

## Consequences

Good:

- Upload latency no longer grows with every new processing step, and a failed scan or thumbnail doesn't fail the upload.
- New features subscribe to events. Blob_storage doesn't change, and services stay independent.
- Large uploads straight to S3 become possible, because nothing depends on Blob_storage holding the request open.
- Users can be told about results after they've left the page.

Bad:

- A broker is new infrastructure to run, monitor and back up, locally in `compose.yaml` and on AWS.
- The system becomes eventually consistent. A file can be listed while its scan hasn't finished, so the frontend and the API must show and respect `status` (for example no download link until a scan passes, if scanning is required).
- At-least-once delivery means duplicates. Every consumer has to be idempotent, and that has to be tested, not assumed.
- The outbox needs somewhere to live. Blob_storage has no database ([ADR 0003](0003-file-listing-in-blob-service.md)), so the outbox is either S3 objects under an `outbox/` prefix or the first small database the service gets. That choice is part of the follow-up ADR.
- Debugging spans several services and a queue. Request ids in every event and log line are what keep it workable.

## Alternatives considered

- **Keep everything synchronous**: simplest, and fine today. It can't serve files over 25 MB well, ties upload time to processing time, and can't notify anyone outside the tab. This ADR keeps it until a trigger arrives.
- **Background jobs inside Blob_storage** (an in-process queue or a Bun worker): no new infrastructure, but jobs are lost on restart, don't spread across instances, and every new feature still lands in Blob_storage's code.
- **Direct HTTP calls from Blob_storage to each interested service**: easy to start, but Blob_storage has to know every consumer, and one slow or down service slows or fails uploads.
- **S3 event notifications** (bucket events to SQS/SNS/Lambda): no outbox code, but tied to AWS, not available on S3Mock locally, and the events carry only the object key, not the record or the request id.
- **Publish to the broker directly after the S3 write, without an outbox**: fewer moving parts, but a crash or broker outage between the two steps silently loses the event.
