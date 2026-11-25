# 0010. Async upload notifications, only when uploads stop being synchronous

## Status

Proposed, 2026-11-25.

## Context

We want users to find out when an upload has finished. Today the HTTP response already tells them. `POST /upload` is synchronous ([File storage](../architecture/file-storage.md#upload)): Blob_storage reads the whole file into memory, hashes it, writes the bytes and then the record to S3, and only then answers with the record. A queue, a worker and a push channel would only repeat what the browser already knows.

That changes once one of these becomes true:

1. **Files larger than `MAX_UPLOAD_BYTES` (25 MB).** Pushing large files through the service's memory doesn't scale. They have to go straight from the browser to S3, so Blob_storage no longer sees the upload end.
2. **Work after the file is stored.** Virus scanning, thumbnails or text extraction must not hold the upload request open. A file then goes from "uploaded" to "ready" (or "rejected") some time after the response.
3. **Notifications outside the uploading tab.** Email, another device, or another user sharing a folder.
4. **Other services reacting to uploads.** For example quotas, an audit trail or todos_service.

There's no database: S3 is the index ([ADR 0003](0003-file-listing-in-blob-service.md)). Every service logs JSON with a request id ([ADR 0006](0006-json-logs-and-request-ids.md)).

## Decision

**Now:** keep the synchronous upload and add no broker. The response is the notification. blob_frontend can show a progress bar from the browser's upload progress events.

**When the first trigger above arrives**, switch to direct uploads with event-driven notifications:

```mermaid
sequenceDiagram
    participant B as Browser
    participant G as Gateway
    participant S as Blob_storage
    participant S3
    participant Q as SQS
    participant R as Redis
    B->>G: POST /api/blob/uploads {name, size, type}
    G->>S: POST /uploads
    S->>S3: write <id>.json (status: pending)
    S-->>B: {id, presigned PUT or multipart URLs}
    B->>S3: PUT bytes
    B->>S: POST /uploads/:id/complete
    S->>S3: HEAD <id>, check size and type
    S->>S3: write <id>.json (status: uploaded)
    S->>R: publish upload.completed
    S3-->>Q: ObjectCreated (backstop)
    Q-->>S: worker finishes uploads nobody completed
    R-->>S: event for this user
    S-->>B: server-sent event on GET /events
```

1. `POST /uploads` checks the token and the declared size, writes a pending record and returns a presigned `PUT` URL, or presigned part URLs for multipart uploads.
2. The browser uploads straight to S3, then calls `POST /uploads/:id/complete`. Blob_storage checks the object with `HEAD` and marks the record `uploaded`.
3. An S3 `ObjectCreated` notification goes to SQS. A worker in Blob_storage completes any upload whose client never called `complete`. Both paths key on the file id, so running both is harmless.
4. Status changes are published on Redis pub/sub (`Bun.redis`) as `upload.completed`, `upload.ready` or `upload.rejected`, with `fileId`, `ownerId` and `requestId`. Processing jobs, when we add them, use the same events.
5. Blob_storage serves `GET /events` as server-sent events (SSE) for the caller's own files, through the gateway as `/api/blob/events`. Any instance can deliver any event because they all subscribe to Redis. If the stream drops, the frontend falls back to polling the file's record.
6. Locally, S3Mock sends no event notifications, so the `complete` call is the only path. Redis runs as a container in Blob_storage's `compose.yaml`.

Consumers must be idempotent, because SQS and the two completion paths can deliver the same event more than once. Messages that keep failing go to a dead-letter queue.

## Consequences

Good:

- No upload size limit in the service, and file bytes never pass through it in either direction.
- The user gets a notification in every open tab, and later by other channels, when the file is actually ready rather than merely stored.
- Processing steps and other services subscribe to events instead of being called by Blob_storage.
- The `requestId` in each message lets one query in Loki follow an upload from start to finish.

Bad:

- New infrastructure: SQS (with a dead-letter queue) and Redis, plus the IAM and S3 notification setup in [Running on AWS](../operations/aws.md).
- The record gains a `status`. `GET /files` must hide or label pending files, and abandoned uploads leave pending records and objects behind. An S3 lifecycle rule must expire them, along with incomplete multipart uploads.
- For direct uploads, Blob_storage no longer computes the SHA-256 as the bytes arrive. It needs S3's checksum (`x-amz-checksum-sha256` on the presigned `PUT`) or a processing step to read the object back.
- SSE needs a long-lived connection through the Next.js proxy and the gateway. Neither may buffer the response, and the gateway's rate limit must not count the stream as many requests.
- More ways to fail: a stuck queue or a dead Redis delays notifications. Both need alerts in Grafana ([Observability](../operations/observability.md)).

## Alternatives considered

- **Build it now**: all the costs above for no benefit while uploads stay synchronous and under 25 MB.
- **Notify from inside the synchronous request**: solves neither large files nor post-upload processing.
- **WebSockets instead of SSE**: the browser only listens, so two-way messaging isn't needed. SSE is plain HTTP, so the proxy and the gateway handle it more easily, and the browser reconnects on its own.
- **Polling only**: simple and kept as the fallback. As the main channel it means many empty requests and slow updates.
- **Kafka or NATS as the event bus**: more to run than this system needs. Revisit if events need replay or many independent consumers.
- **Only S3 notifications, with no `complete` call**: doesn't work with S3Mock locally, and AWS notifications can arrive late. The `complete` call gives a fast path, and the notification is the safety net.
