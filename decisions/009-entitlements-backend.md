# 009 — Entitlements computed in the backend

**Status:** Decided

## Context
Two access models (subscription, purchase) need one authoritative rule for what a user can play.

## Choice
`IEntitlementService.CanPlay(userId, trackId)` returns true if **any** holds:
1. Active subscription (`status = Active` and `now < current_period_end`).
2. Purchase of the track.
3. Purchase of the album containing the track.

Otherwise: **403 + 30 s `previewUrl`** (freemium experience, useful paywall).

## Decided edge cases
- Expired subscription: catalog access lost; **purchases always kept**.
- Simulated refund: `Payment = Refunded` and the `Purchase` is removed (only case where a purchase is deleted). **Not implemented** (2026-12-04): only subscription cancellations are handled, so nothing deletes a purchase.
- Album gains tracks later: a purchased album includes everything it has, today and tomorrow.
- Buying an album while owning single tracks: accepted with no discount, showing "You already have X of N" (prorated discount = optional extra).
- Double purchase: blocked by partial unique indexes on (`UserId`, `TrackId`) and (`UserId`, `AlbumId`).

## Data model (Billing)
`Plan`, `Subscription`, `Payment` and `Purchase`: columns and constraints in [018](018-database-schema.md). Catalog `Track` and `Album` have `PriceCents`, `Currency` and `StoreProductId`. Money = integer cents + ISO 4217; timestamps ISO 8601 UTC.

**Changed 2026-11-26** (approved with 017/018):
- `Purchase.item_id` became nullable `TrackId` / `AlbumId`, so both can have FKs; this replaces `UNIQUE(user_id, item_type, item_id)`.
- `Plan.code` (`monthly`/`annual`) was dropped: `Interval` identifies the plan, and `PlanCode` is now the public UUID.
- `Currency` was added to `Payment` and `Purchase`.

In the endpoints below, `planCode` is that UUID (read from `GET /v1/plans`); `itemId` and `{id}` carry the item's public code, never the internal ID.

## Endpoints
```
GET    /v1/plans
POST   /v1/subscriptions                  { planCode, paymentMethod }   (Idempotency-Key)
DELETE /v1/subscriptions/current          → cancels at period end
POST   /v1/purchases                      { itemType, itemId, paymentMethod }   (Idempotency-Key)
GET    /v1/me/entitlements
GET    /v1/me/purchases
GET    /v1/tracks/{id}/stream             → 200 signed URL | 403 + previewUrl
POST   /v1/storekit/transactions          { productId, transactionId, expiresDate }   (demo mode)
```

**Implementation status (2026-12-04):**

| Endpoint | State |
|---|---|
| `GET /v1/plans`, `GET /v1/me/entitlements`, `GET /v1/tracks/{id}/stream` | Implemented |
| `POST /v1/storekit/transactions` | Implemented (VIBR2-1111) |
| `DELETE /v1/subscriptions/current` | Implemented (VIBR2-1111): sets `CancelAtPeriodEnd`, returns the entitlements, repeating it changes nothing, `404` without a current subscription |
| `POST /v1/subscriptions`, `POST /v1/purchases`, `GET /v1/me/purchases` | Not implemented ([open-questions](../open-questions.md)) |

- `GET /v1/me/entitlements` returns `{ hasActiveSubscription, subscription, purchasedTrackIds, purchasedAlbumIds }`; `subscription` is `{ planId, interval, status, currentPeriodEnd, cancelAtPeriodEnd }` or `null`.
- Once the period ends, a canceled subscription reads as `Canceled` and any other as `Expired`.

## Lock flag in catalog reads
**Changed 2026-12-06** (requested by the user; VIBR2-1148): the iOS app must not apply access rules, so catalog reads carry the answer.

- `TrackResponse` and `AlbumResponse` have a required boolean `isLocked`, computed for the authenticated user. Covered: `listTracks`, `getTrack`, `listAlbums`, `getAlbum`, `listAlbumTracks`, `listArtistAlbums`. `operationId`s are unchanged. `TrackAlbum` (the album nested in a track) has no flag.
- **Track:** locked unless the user has an active subscription, a purchase of the track, or a purchase of its album. This is exactly the `CanPlay` rule, so the lock icon and the `403` on `GET /v1/tracks/{id}/stream` cannot disagree.
- **Album:** locked unless the user has an active subscription or a purchase of that album. Buying single tracks does **not** unlock the album, so an album can be locked while some of its tracks are not.
- **How:** Catalog cannot reference Billing (Billing already references Catalog). Catalog declares `ICatalogAccess`; Billing implements it on top of `IEntitlementService.GetAsync`. Rights are read once per request, not per item.
- **Caching:** the ETag hashes the body, so it differs per user and changes after a purchase or when the subscription ends. Responses stay `Cache-Control: private`.
- A deleted account gets `401` on these reads, like `GET /v1/me/entitlements`.
- `GET /v1/me/entitlements` stays: the app still needs it for the subscription state and for refreshing the locks after a purchase.
- Contract release: `vibra-contracts` v0.10.0 (backward-compatible addition).

## Offline downloads
**Decided 2026-12-15** (VIBR2-1223).

- `GET /v1/tracks/{id}/download` → `200 { url, expiresAt, availableUntil }` | `403` `urn:vibra:problem:download-locked`. It grants exactly when `CanPlay` does; previews cannot be downloaded.
- `availableUntil` is `null` when the track or its album is purchased (a purchase wins over a subscription) and `current_period_end` when access comes only from the subscription. The app stores it and does not work out rights itself.
- **When the subscription expires, the download is locked and the file is kept.** Past `availableUntil` the app asks the endpoint again before playing: a renewal unlocks it without downloading again; a `403` or no connection keeps it locked. Purchased downloads never lock.
- Rejected: deleting the file at expiry (a renewal would mean downloading the FLACs again) and keeping it playable (one month of subscription would give the catalog forever).
- Signing out or losing the session deletes all downloads on the device, purchased ones included.
- **Known limitations:** not DRM. The FLAC is not encrypted and expiry is checked against the device clock. A refund is not seen by a download already marked as purchased. Production would use encrypted assets with license renewal.
- Contract release: `vibra-contracts` v0.16.0 (backward-compatible addition).

## Consequences
Every rule and edge case needs a test; billing tests use a fake `TimeProvider`. Payment side: [010](010-simulated-payments-storekit2.md).
