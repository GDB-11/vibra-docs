# Open questions and items to verify

The initial planning decisions were closed on 2026-11-23. What remains is verification, mainly as **Sprint 1 spike tasks**, plus the items under "Still to decide".

## To verify (Sprint 1 spikes)

| Item | Related |
|---|---|
| OpenAPI 3.1 chosen (3.2 is preliminary in the generator); confirm the generator processes the real .NET 11 export pinned to 3.1 | [005](decisions/005-rest-openapi-swift-client.md) |
| `AVPlayer` plays and seeks a remote FLAC through R2/CDN with signed access and range requests | [003](decisions/003-audio-storage-cdn.md), [004](decisions/004-audio-format-flac.md) |
| Signed URLs vs CDN custom domain on R2 (presigned URLs use the S3 endpoint) | [003](decisions/003-audio-storage-cdn.md) |
| Current R2 free-tier limits and Cloudflare terms for audio on the free plan | [003](decisions/003-audio-storage-cdn.md) |
| Rip format of the purchased CD (FLAC or WAV) | [004](decisions/004-audio-format-flac.md) |
| Exact version number of "latest iOS" against installed Xcode | [008](decisions/008-ios-mvvm-local-packages.md) |
| CDN domain setup for `vibra-images`; cover widths (proposal: 300, 600, 1200 px) | [003](decisions/003-audio-storage-cdn.md) |
| Whether local StoreKit transaction IDs repeat after clearing transactions in Xcode (the backend also compares the product or the covered period) | [018](decisions/018-database-schema.md) |
| End-to-end purchase and cancellation from the iOS Simulator against the backend | [010](decisions/010-simulated-payments-storekit2.md) |
| The `vibra-db` migrations run through DbUp, including the `$$` function bodies | [018](decisions/018-database-schema.md) |

## Still to decide

| Item | Related |
|---|---|
| Which features to cut if time runs short. Sprint 3 keeps both Library and offline downloads (priority media/baja, cut first) | [build-order.md](build-order.md) |
| Write `scripts/sync-db.sh` in `vibra-backend` (with the first migrations) | [002](decisions/002-postgres-dapper-npgsql.md) |
| Build and test the `Plan` model change in `vibra-ios` on a Mac | [018](decisions/018-database-schema.md) |
| `IngestJob."Status"` values (first task of Sprint 3 ingest) | [018](decisions/018-database-schema.md) |
| Role of `POST /v1/subscriptions`, `POST /v1/purchases` and `GET /v1/me/purchases` given the StoreKit flow (not scheduled in Sprint 2) | [009](decisions/009-entitlements-backend.md), [010](decisions/010-simulated-payments-storekit2.md) |

## Closed (2026-12-15)
The 4 research documents live in `research/`, in Spanish; the first one is [research/storekit-2.md](research/storekit-2.md).
Offline downloads when a subscription expires: locked, file kept, unlocked by a renewal; purchased downloads never lock ([009](decisions/009-entitlements-backend.md)).

## Closed (2026-12-06)
Artist pictures: nullable `Artist."ImageKey"` at `artists/{ImageKey}/{width}.jpg`, same widths as covers ([018](decisions/018-database-schema.md), [003](decisions/003-audio-storage-cdn.md)) · Inicio becomes curated shelves (new releases, featured artists, Tus compras); no "Todas las canciones" · Buscar and Mis compras (in Biblioteca) added to Sprint 3.
App Intents confirmed as the 4th native tool, planned in Sprint 3 ([ios-native-tools.md](ios-native-tools.md)).

## Closed (2026-12-05)
The Cloudflare Worker serves `previews/`: a 30 s preview played in the Run.cloud simulator through the deployed backend ([003](decisions/003-audio-storage-cdn.md)).

## Closed (2026-12-04)
Cancellations reach the backend through `DELETE /v1/subscriptions/current`; refunds are not handled ([009](decisions/009-entitlements-backend.md), [010](decisions/010-simulated-payments-storekit2.md)) · entitlements response shape ([009](decisions/009-entitlements-backend.md)) · plan prices: monthly S/ 16.90, annual S/ 149.90 (`vibra-db/seeds/0002_plans.sql`).

## Closed (2026-11-23)
DbUp compatible with .NET 11 (spike, 2026-11-23) · Sprint length (3 × 8 days) · 3 native tools confirmed · DbUp · Hetzner VPS + Cloudflare R2/CDN · lossless for everyone · Simulator only · latest iOS · skeletons in Sprint 1 · catalog from owned CD.
