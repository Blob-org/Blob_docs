# Running on AWS

Locally, Blob_storage keeps files in S3Mock. This page moves it to a real S3 bucket, step by step, and shows how to check the result with the AWS CLI. Only Blob_storage talks to S3: no other service changes.

!!! warning "Never commit keys"
    Access keys go in `.env`, which is git-ignored, or in your secrets store. Never in `compose.yaml`, a README or a PR. If a key leaks, **delete it in IAM immediately**, then create a new one. See [Rotate S3 keys](../runbooks/rotate-s3-keys.md).

## 1. Account basics

1. Create an AWS account.
2. Turn on **MFA for the root user** (IAM → Security credentials → Assign MFA). After that, don't use the root user for daily work.
3. Set a **budget alert**: Billing and Cost Management → Budgets → Create budget → a monthly cost budget, for example $5, with an email alert. S3 for a few test files costs cents, but a leaked key can cost much more.

## 2. A personal login

Set up **IAM Identity Center** (search "IAM Identity Center" → Enable). Create a user for yourself and give it the `AdministratorAccess` permission set on the account. Sign in through the access portal URL it gives you, not as root.

For the CLI, use the same login:

```bash
aws configure sso          # once: portal URL, region, account, permission set; name the profile e.g. "admin"
aws sso login --profile admin
aws sts get-caller-identity --profile admin
```

## 3. The bucket

S3 → **Create bucket**:

- **Name:** globally unique, for example `blob-storage-<you>`.
- **Region:** the one closest to you, for example `eu-central-1`.
- **Block all public access:** leave it **on**. Files are only reachable through presigned links, which work on a private bucket.

Or with the CLI:

```bash
BUCKET=blob-storage-you
REGION=eu-central-1
aws s3api create-bucket --bucket "$BUCKET" --region "$REGION" \
  --create-bucket-configuration LocationConstraint="$REGION" --profile admin
aws s3api get-public-access-block --bucket "$BUCKET" --profile admin   # all four should be true
```

(In `us-east-1`, leave out `--create-bucket-configuration`.)

## 4. A service user with the least-privilege policy

The service gets its own IAM user with only what Blob_storage does: write, read and delete objects under `files/`, run multipart uploads there, and list that prefix. This is the policy from Blob_storage's README.

1. IAM → Users → **Create user**, for example `blob-storage-service`, without console access.
2. On the user, **Add permissions → Create inline policy**, JSON tab, and paste this with your bucket name instead of `<bucket>`:

    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Effect": "Allow",
          "Action": [
            "s3:PutObject",
            "s3:GetObject",
            "s3:DeleteObject",
            "s3:AbortMultipartUpload",
            "s3:ListMultipartUploadParts"
          ],
          "Resource": "arn:aws:s3:::<bucket>/files/*"
        },
        {
          "Effect": "Allow",
          "Action": "s3:ListBucket",
          "Resource": "arn:aws:s3:::<bucket>",
          "Condition": { "StringLike": { "s3:prefix": "files/*" } }
        },
        {
          "Effect": "Allow",
          "Action": "s3:ListBucketMultipartUploads",
          "Resource": "arn:aws:s3:::<bucket>"
        }
      ]
    }
    ```

3. On the user, **Security credentials → Create access key** → "Application running outside AWS". Copy the key id and secret now: the secret is shown only once.

| Statement | Why the service needs it |
| --- | --- |
| `s3:PutObject` on `files/*` | `POST /upload`, and starting, uploading parts of and completing a multipart upload. A presigned part URL only works if the signer may `PutObject`. |
| `s3:GetObject` on `files/*` | Download links, the checksum consumer, and checking an object's size or existence. A presigned URL only works if the signer may `GetObject`. |
| `s3:DeleteObject` on `files/*` | Deleting a file, account erasure, and removing a multipart object whose size doesn't match. |
| `s3:AbortMultipartUpload` on `files/*` | Cancelling an upload, the expiry sweeper, and erasure. |
| `s3:ListMultipartUploadParts` on `files/*` | Completing and resuming an upload: the part list comes from S3, not the browser. |
| `s3:ListBucket` with `s3:prefix` `files/*` | `GET /files` and erasure list the caller's `files/<user>/` prefix. |
| `s3:ListBucketMultipartUploads` on the bucket | Erasure aborts every open upload under the user's prefix, including ones no database row knows about. |

No bucket settings and nothing outside `files/`. Without the delete and multipart permissions, large uploads fail to complete and deleting a file or an account fails with `AccessDenied`.

`scripts/configure-bucket.ts` (bucket CORS and the cleanup rule for abandoned uploads, [ADR 0012](../decisions/0012-direct-to-s3-multipart-uploads.md)) needs `s3:PutBucketCORS` and `s3:PutLifecycleConfiguration`. Run it once with your admin profile, never with the service's key.

!!! note "Later: a role instead of keys"
    When the service runs on AWS (ECS, EC2), attach the same policy to a task role or instance profile and drop the access key. Bun's S3 client then picks up temporary credentials. This is on the [security checklist](security.md).

## 5. Point Blob_storage at the bucket

Blob_storage's `compose.yaml` still hardcodes S3Mock (`S3_ENDPOINT`, `test`/`test`), so for now run the service with Bun instead of compose. In your Blob_storage checkout, create `.env`:

```bash
# .env (git-ignored)
S3_BUCKET=blob-storage-you
S3_REGION=eu-central-1
S3_ACCESS_KEY_ID=AKIA...
S3_SECRET_ACCESS_KEY=...
# No S3_ENDPOINT and no S3_PUBLIC_ENDPOINT: both default to AWS.
```

Then stop the compose stack (it holds port 3000) and start the service:

```bash
docker compose down          # in Blob_storage
bun install
bun run dev                  # http://localhost:3000, reads .env
```

auth_service must be on `localhost:4000` (its compose stack is fine): Blob_storage fetches the public keys from `http://localhost:4000/.well-known/jwks.json` by default.

Through the gateway, change `BLOB_URL` in Blob_api_gateway's compose file to `http://host.docker.internal:3000`, or run the gateway with Bun too (`bun run dev`, which defaults to `http://localhost:3000`). On Linux, `host.docker.internal` needs `extra_hosts: ["host.docker.internal:host-gateway"]` on the gateway service.

!!! note "Open item"
    Making the S3 settings in Blob_storage's `compose.yaml` overridable from `.env` would let the whole stack run against AWS without these workarounds.

## 6. Verify

Upload a file with the [curl walkthrough](../api/index.md#walkthrough-with-curl), then look in the bucket with your admin profile:

```bash
aws s3 ls "s3://$BUCKET/files/" --recursive --profile admin
```

Each upload is two objects: `files/<user id>/<file id>` (the bytes) and `files/<user id>/<file id>.json` (the record). The download link from `GET /api/blob/download/<id>` now starts with `https://<bucket>.s3.<region>.amazonaws.com/`.

Check the service user can't do more than it should:

```bash
aws configure --profile blob-service      # the service user's key, region of the bucket
aws s3 ls "s3://$BUCKET/files/" --profile blob-service          # allowed
aws s3 ls "s3://$BUCKET/" --profile blob-service                # AccessDenied: prefix isn't files/*
aws s3api get-bucket-cors --bucket "$BUCKET" --profile blob-service  # AccessDenied: no bucket settings
```

If uploads now fail with `502 Storage unavailable`, the blob log line `storage request failed` has the S3 error. See [S3 unreachable](../runbooks/s3-unreachable.md).

## 7. Sending email with SES

auth_service emails a link to confirm the address when someone signs up ([ADR 0013](../decisions/0013-email-verification.md)). It sends with Amazon SES.

1. **SES → Identities → Create identity.** Choose **Domain** for the domain the app's mail comes from (better deliverability), or **Email address** for a quick test. For a domain, add the DKIM records SES shows to your DNS and wait until the identity shows **Verified**.
2. **Leave the sandbox.** New accounts can only send to verified addresses, so real users would get nothing. **SES → Account dashboard → Request production access**, and describe the mail (sign-up confirmation only, low volume). AWS answers within a day.
3. **Give auth_service permission to send**, only from that identity. Attach this to its IAM user or task role, with your region, account id and identity (`example.com` or the address):

    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Effect": "Allow",
          "Action": "ses:SendEmail",
          "Resource": "arn:aws:ses:<region>:<account id>:identity/<identity>"
        }
      ]
    }
    ```

4. **Configure auth_service:**

    ```bash
    MAIL_TRANSPORT=ses
    MAIL_FROM="Blob storage <no-reply@example.com>"   # an address of the verified identity
    SES_REGION=eu-central-1                            # where the identity is
    APP_URL=https://files.example.com                  # links go to $APP_URL/verify-email (required)
    # Credentials: AWS_ACCESS_KEY_ID / AWS_SECRET_ACCESS_KEY, a profile, or the task role
    ```

5. **Verify:** sign up with an address you can read. The email should arrive within a minute, and auth_service logs `verification email sent`. A `verification email failed` line has SES's reason: `MessageRejected` usually means the sender isn't verified or the account is still in the sandbox, and `AccessDenied` means the policy above is missing.

Locally, compose uses `MAIL_TRANSPORT=log`: nothing is sent, and the link is in auth's log on the line `email not sent (MAIL_TRANSPORT=log)`. The Docker image sets `NODE_ENV=production`, so auth_service won't start without `MAIL_TRANSPORT`, nor without `APP_URL` (so links can't point to localhost by accident), which must be an `http(s)` URL with no query or fragment, and with `ses` it also needs `MAIL_FROM` and a region (`SES_REGION` or `AWS_REGION`).

## The AWS CLI against S3Mock

The same CLI works against the local S3Mock, which is handy to see what Blob_storage wrote. Add a profile:

```ini
# ~/.aws/config
[profile s3mock]
region = us-east-1
endpoint_url = http://localhost:9090
```

```ini
# ~/.aws/credentials
[s3mock]
aws_access_key_id = test
aws_secret_access_key = test
```

```bash
aws --profile s3mock s3 ls s3://blobs/ --recursive
aws --profile s3mock s3 cp s3://blobs/files/<user id>/<file id>.json -
```

`endpoint_url` in a profile needs AWS CLI v2.13 / v1.29 or newer. S3Mock accepts any credentials and doesn't check signatures, so it can't tell you whether a policy or an expiring link works: test those against AWS.
