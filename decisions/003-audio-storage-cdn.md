# 003 — Audio in private object storage + CDN

**Status:** Decided, including provider (**Cloudflare R2 + its CDN**, free tier, 2026-11-23). Backend hosting: **Hetzner VPS**.

## Context
Audio files are large; the API should not carry them.

## Options considered
- **Cloudflare R2 + CDN (chosen):** S3-compatible, so the ingest flow below stays as written; free egress and a free storage tier.
- Hetzner Object Storage: S3 model, one provider, but no CDN.
- Files on the VPS disk behind nginx/Caddy: cheapest, but would need polling instead of storage events and `secure_link` signing.
- Azure Blob / S3: not chosen.
- Audio in the DB: rejected by principle.

## Choice
Audio in private object storage with short-lived signed URLs, delivered via CDN. Never in the DB, **never through the API**.

| Data | Where | Notes |
|---|---|---|
| Metadata, users, playlists, billing | PostgreSQL | Source of truth |
| Audio | Private object storage | Short-lived signed URLs |
| Cover art | Separate R2 bucket, read via CDN | 2–3 sizes generated at ingest |
| Cache/sessions | Valkey | Optional ([012](012-valkey-cache.md)) |

### Buckets and object keys (2026-11-26)
Both buckets exist.

| Bucket | Access | Object key |
|---|---|---|
| `vibra-music` | Private, signed URLs | `tracks/{FileKey}.flac`, `previews/{FileKey}.m4a`, `uploads/{UploadKey}.flac` |
| `vibra-images` | Read through CDN | `covers/{CoverKey}/{width}.jpg`, `artists/{ImageKey}/{width}.jpg` (artists added 2026-12-06) |

- **A new UUIDv4 per file**, separate from the entity's `<Table>Code` ([018](018-database-schema.md) stores the keys). Rejected: naming files after the album or track code (no extra column, but a replaced file keeps its address and caches may serve the old one).
- A replaced file gets a new key and objects are never overwritten, so covers can be cached long-term. Old objects are deleted manually.
- Store only the UUIDs and derive object keys from them; never store full URLs.
- **Cover widths (2026-11-27):** a width never exceeds the source image. The demo album's source is 800×800, so its widths are 300, 600 and 800 (not the proposed 1200). The catalog API builds cover URLs only when `Images:BaseUrl` is configured; the width list is configuration, not stored per album. **Upload pending.**

**Ingest flow (changed 2026-12-14, VIBR2-1200):** an admin creates an ingest job → pre-signed upload URL → upload `.flac` to R2 → **the admin confirms the upload to the API** → the worker **polls the job table**, validates the file (FFmpeg/ffprobe), extracts its metadata, copies the validated bytes to `tracks/{FileKey}.flac` and a 30 s AAC preview to `previews/{FileKey}.m4a` → track marked `Ready`.

- **Replaces the storage event.** R2 event notifications go through Cloudflare Queues, which needs a queue, another token and a consumer. A confirm call plus polling needs none of that and can be tested locally.
- Admins are the accounts listed in `Admin:UserCodes`; there are no roles ([018](018-database-schema.md)).
- The API and worker use an R2 API token limited to `vibra-music` (S3 API).
- **Preview (2026-12-14, VIBR2-1205):** `Ready` waits for it, so an ingested track always answers `403` with a `previewUrl`. A failed preview step is retried like any infrastructure failure. 30 s of stereo AAC 128 kbps with fades, from second 30 when the track lasts at least 60 s, otherwise from the start (the same settings as `vibra-cdn-worker/scripts/vistas-previas.py`).
- **Pending:** Vorbis tags and embedded cover art.

## Consequences
- Signed URL lifetimes short; never log full signed URLs.
- Hosting: a cheap **Hetzner VPS** (about US$7/month, user's estimate) runs the API, worker, Postgres and Valkey as Podman containers ([016](016-podman-containers.md)). R2 holds audio and cover art.

## Open items (all **to verify**, Sprint 1 spike with #4/#8)
- Current R2 free-tier limits and pricing.
- Cloudflare terms for serving audio through its CDN on the free plan.
- Short-lived signed URLs: R2 presigned URLs work on the S3 endpoint, not on a CDN custom domain. Confirm how signed access is combined with CDN caching (e.g. Worker or token validation) and that `AVPlayer` range/seek works through it.
- CDN domain setup for `vibra-images`.
- Cover widths for sources other than 800×800 (Sprint 3 ingest).
