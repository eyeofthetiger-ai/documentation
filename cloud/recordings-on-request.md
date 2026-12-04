# Recordings Kept on Your EOT-1

Continuous recording at high resolution can produce more video than a site's
internet link should carry. Your EOT-1 can keep its segments and send only what
you ask for: whole segments, short clips cut on the EOT-1, either into the
EyeOfTheTiger cloud or straight into your own storage.

All of this is `POST /api/v1/cameras/:id/library/request-upload` (MCP tool
`request_library_upload`). Every request answers at once with a status per
entry and never waits for the upload: send the same request again every few
seconds to poll.

## Keep segments on the EOT-1

Each camera has an upload policy: `all` (the default, every finished segment
uploads) or `on_request`.

```bash
curl -X POST "https://platform.eyeofthetiger.ai/api/v1/cameras/$CAMERA/continuous-recording/upload-policy?policy=on_request" \
  -H "x-api-key: $EOT_API_KEY"
```

With `on_request`, segments stay on your EOT-1 and only their details (time
range, size, camera) reach the cloud library, listed with
`status: "on_device"`. Snapshots and clips you take always upload. When the
EOT-1's disk limit deletes its oldest segments, their entries turn `gone`.

## Fetch whole segments

```bash
curl -X POST "https://platform.eyeofthetiger.ai/api/v1/cameras/$CAMERA/library/request-upload" \
  -H "x-api-key: $EOT_API_KEY" -H "content-type: application/json" \
  -d '{"from": "2026-11-13T20:00:00Z", "to": "2026-11-13T20:30:00Z"}'
```

Pass one `entry_id` (`"2026-11-13/20-00-00"`), or `from` and `to` for every
segment overlapping that range (at most 50).

| Status | Meaning |
|---|---|
| `ready` | In the cloud. `url` is a short-lived download link; `expires_at` is when the cloud copy is deleted (7 days) |
| `uploading` | Requested; your EOT-1 is sending it. Poll again |
| `on_device` | On the EOT-1 and not requested yet (library listings) |
| `device_offline` | Your EOT-1 isn't connected. A requested segment uploads when it reconnects |
| `gone` | Deleted on the EOT-1 by its disk limit, with no cloud copy |

## Cut a clip on the EOT-1

To fetch a few seconds rather than a whole segment (10 minutes by default),
add `start_s` and `end_s`: seconds into that segment, at most 120 s apart. Your
EOT-1 cuts the range and uploads only the clip.

```bash
curl -X POST "https://platform.eyeofthetiger.ai/api/v1/cameras/$CAMERA/library/request-upload" \
  -H "x-api-key: $EOT_API_KEY" -H "content-type: application/json" \
  -d '{"entry_id": "2026-11-13/20-00-00", "start_s": 190, "end_s": 220}'
# {"entries": [{"entry_id": "2026-11-13/20-00-00~c190-220", "status": "uploading",
#               "parent_id": "2026-11-13/20-00-00", ...}]}
```

The clip is its own entry, `<entry_id>~c<start>-<end>`, with `parent_id` and
`clip_offset_s`: where the file really starts in the segment. A cut starts on
the keyframe at or before `start_s`, so a clip can begin a second or two early.
Poll with the same body, or with the clip's own id. A bad range is a `400`; if
the EOT-1 can't cut the segment, `502`. Needs EOT-1 software v1.19.0 or later.

## Deliver straight to your own storage

Add `"destination": {"url": "<signed PUT URL>"}` and your EOT-1 uploads the
file directly to your bucket, ahead of anything else queued. Nothing is kept in
the EyeOfTheTiger cloud, and nothing passes through it.

- The URL must be https on `storage.googleapis.com` (a GCS V4 signed URL for
  `Content-Type: video/mp4`), unless your organisation has its own allowed
  hosts.
- Redirects are never followed, and the URL is never stored, logged or
  returned. Sign a fresh one per request if you like: a delivery is known by
  the object it names, not the signature.
- Statuses: `uploading`, `delivered`, `failed` (with `error`), `gone`,
  `device_offline`. Polling never starts a second upload; a failed delivery is
  reported once and tried again on the next request.

**Whole segment:** `{"entry_id": "2026-11-13/20-00-00", "destination": {"url": "..."}}`.

**A clip:** send the clip's own id as `entry_id` (EOT-1 software v1.20.0 or
later):

```bash
curl -X POST "https://platform.eyeofthetiger.ai/api/v1/cameras/$CAMERA/library/request-upload" \
  -H "x-api-key: $EOT_API_KEY" -H "content-type: application/json" \
  -d "{\"entry_id\": \"2026-11-13/20-00-00~c190-220\", \"destination\": {\"url\": \"$SIGNED_URL\"}}"
# {"entries": [{"entry_id": "2026-11-13/20-00-00~c190-220", "status": "uploading", "clip_offset_s": 188.0, ...}]}
```

`uploading` and `delivered` carry `clip_offset_s`, so you can name and place
the file you receive. Use this form rather than `start_s` and `end_s` with a
`destination`: an EOT-1 too old to deliver clips refuses it, instead of sending
the whole segment up the site's link.

### Signing the URL

Your storage stays yours: create a service account that may only create
objects in your bucket, and sign upload URLs as it. For example, with Google
Cloud:

```bash
gcloud iam service-accounts create clip-upload --project $PROJECT
gcloud storage buckets add-iam-policy-binding gs://$BUCKET \
  --member serviceAccount:clip-upload@$PROJECT.iam.gserviceaccount.com --role roles/storage.objectCreator
gcloud iam service-accounts add-iam-policy-binding clip-upload@$PROJECT.iam.gserviceaccount.com \
  --project $PROJECT --member user:$YOU --role roles/iam.serviceAccountTokenCreator
```

```python
from datetime import timedelta
import google.auth
from google.auth.transport.requests import Request
from google.cloud import storage

creds, _ = google.auth.default(scopes=["https://www.googleapis.com/auth/cloud-platform"])
creds.refresh(Request())
blob = storage.Client().bucket(BUCKET).blob("incoming/2026-11-13_20-00-00~c190-220.mp4")
url = blob.generate_signed_url(
    version="v4", method="PUT", expiration=timedelta(hours=1), content_type="video/mp4",
    service_account_email=f"clip-upload@{PROJECT}.iam.gserviceaccount.com", access_token=creds.token,
)
```

To stop deliveries, remove the service account's access: EyeOfTheTiger holds
no credentials for your storage.

## MCP

`request_library_upload` takes the same things: `camera_id`, then `entry_id`
(or `from` and `to`), optional `start_s` and `end_s`, and optional
`destination_url`.
