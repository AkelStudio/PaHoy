# Handoff — Gig photo pipeline: wide crop + byte-size limit

- **Feature id:** `gig-photo-cropping`
- **Status:** implementation complete — **T01–T10 done**; T11 records this handoff.
- **Spec:** [requirements.md](./requirements.md), [design.md](./design.md),
  [tasks.md](./tasks.md) (this folder).
- **Date:** 2026-09-17.
- **Code repos:** `pahoy-front` (branch `api-migration`), `pahoy-backend` (branch `main`).

> **Revision v4 (2026-09-17):** the gig crop is now **1:1 @ 1280×1280 (square)** and is
> shown as a **rectangular** preview (`aspect-video`, center-cropped). The earlier
> 16:9 @ 1600×900 shape is superseded — see T12 and commit `ff2e07b`.

## Outcome

- Gig photos are cropped to **1:1 @ 1280×1280** (JPEG q0.9) through a generalized,
  ratio-locked `ImageCropper`. The old **400–2000 px rejection gate is gone**, so ordinary
  phone photos (e.g. 4032×3024) now open the cropper instead of being rejected.
  Profile/avatar stays **square 1:1 @ 400×400**.
- Gig upload placeholders are **square** (matching the 1:1 crop); the gig carousel is
  **rectangular** (`aspect-video`) and shows the square image as a center-cropped preview.
- `POST /v1/media/presign` now **requires** an exact `size`; the backend rejects
  anything above the per-type cap (**10 MiB** image/document, **50 MiB** video) with
  `422 VALIDATION_ERROR (details.size)` and signs `Content-Length` into the presigned
  PUT, so an oversized body cannot be stored.
- **No image dimension/aspect contract** exists in the backend (deliberate decision).

## Commit map

### `pahoy-front` — `api-migration`

| Commit | Task |
| --- | --- |
| `18b88e7` | T01 crop presets + pure geometry helpers |
| `95059ec` | T02 rectangular ratio-locked `ImageCropper` |
| `77def7c` | T03 profile call sites use the square preset |
| `1524c12` | T04 gig screens wide crop, remove dimension gate |
| `1175afb` | T05 16:9 gig carousel |
| `ccb7416` | T08 `uploadFile` sends `size` at presign |
| `ff2e07b` | T12 revise gig crop to 1:1 @ 1280×1280, rectangular preview |

### `pahoy-backend` — `main`

| Commit | Task |
| --- | --- |
| `1ec9881` | T07 accept/validate optional `size`, sign `Content-Length` |
| `787289a` | T09 make `size` required + guide/OpenAPI |

Not part of this feature (pre-existing local commits): `17a82eb` (media CORP fix),
`6da7ed3` (media read route), `9a1ca4a` (auth location).

T06 (MinIO spike) and T10 (verification) produced **no commits**.

## Verification (T10)

**Live probes** (register → presign, `:4000`):

```
register: 201
presign without size: 422 {"size":["Required"]}
presign over cap:     422 {"size":["must be ≤ 10485760 bytes for image/png"]}
presign valid size:   200 <key>
PUT exact 2048:       200
PUT larger 2112:      403
```

**T06 MinIO spike:** signed headers `content-length;host`; exact PUT `200`; larger PUT
`403 SignatureDoesNotMatch`; stored object unchanged (4096 bytes) → enforcement works,
no fallback needed.

**Gates**

- Frontend: `npm run build` clean; `npm run test` → **239/239** (36 files).
- Backend: `pnpm -r typecheck` all `Done`; tests — config 16, shared 63, db 6,
  api 162, gateway 16 (all passing).
- `docs/openapi.json` regenerated: `size` is in `required`.

## Decisions & deviations

- Backend enforces **byte size only**; no dimension/aspect validation anywhere.
- `outputSize` was kept as a deprecated square fallback in T02 so the build stayed
  green, then removed in T04 once both profile and gig call sites migrated.
- Rollout order was **optional (T07) → client sends (T08) → required (T09)** so the
  running app never broke between commits.
- Crop canvas composites a **white** background before JPEG export (alpha → white,
  not black).
- Lightbox already used `object-contain`; unchanged.

## Open items

- **Visual confirmation** of the carousel on a gig with photos (left to live testing;
  the class change is not covered by an automated test).
- Out of scope: gig image **key-ownership** validation — image keys are still
  unvalidated strings on gig write (separate security task, OQ6).
- Nothing pushed or merged: `pahoy-front@api-migration` and `pahoy-backend@main`
  (now 5 ahead of `origin/main`) are local-only.
- `pahoy-front/package-lock.json` has a pre-existing dependency bump left untouched.
