# Requirements — Gig photo pipeline: wide crop + byte-size limit

- **Feature id:** `gig-photo-cropping` (scope expanded; name kept for continuity)
- **Planning repo:** `PaHoy` (this doc). **Code repos:** `pahoy-front`, `pahoy-backend`.
- **Affected surfaces:**
  - `pahoy-front`: `/gigs/new` (`nueva-chamba-screen.tsx`), gig edit (`edit-chamba-screen.tsx`),
    gig carousel (`gig-overview.tsx`), shared `ImageCropper`.
  - `pahoy-backend`: media presign size enforcement, OpenAPI + integration guide.
- **Status:** Draft v3 — **awaiting approval (Phase 1)**.
- **Revision notes:**
  - v1 proposed square gig crops.
  - v2 changed to wide gig crops + a backend **dimension/aspect contract**.
  - **v3 (2026-09-17): no image-dimension contract. The backend enforces only the stored
    byte-size limit.**
  - **v4 (2026-09-17, current): the gig image is cropped 1:1 @ 1280×1280 (square) and shown
    as a rectangular preview (center-cropped). Anywhere this document still says "wide",
    "16:9", or "1600×900", read the v4 shape. Byte-size enforcement is unchanged.**
    Profile/avatar remains square 1:1 @ 400×400.

---

## 1. Problem

Two coupled problems:

**P1 — Rejections block the existing cropper (frontend).**
`/gigs/new` and the gig edit screen run a pre-crop dimension gate (`400–2000` px on both
axes). Most phone photos exceed 2000 px (e.g. 4032×3024), so they are rejected with an
inline error and the cropper never opens. The gate is redundant because the cropper outputs
a fixed, already-compliant image.

**P2 — The byte-size limit is not actually enforced, and the wrong shape is cropped
(backend + display).**
- Presign only allow-lists content types and returns an **advisory** `X-Presigned-Size-Limit`
  header; nothing verifies the size of what is actually stored, despite a code comment
  claiming it is "validated later via metadata". The cap today is effectively client-side
  only.
- The cropper is hard-coded **square**, but the gig carousel renders a **wide** strip
  (`gig-overview.tsx`: `h-56` container, `object-cover`), so square uploads are
  center-cropped and lose content, and 400 px output looks soft on modern displays.

### Evidence

| Item | Location |
| --- | --- |
| Pre-crop dimension gate (new) | `pahoy-front/src/pages/nueva-chamba-screen.tsx:112-148` |
| Pre-crop dimension gate (edit) | `pahoy-front/src/pages/edit-chamba-screen.tsx:158-189` |
| Square-only cropper | `pahoy-front/src/components/application/image-cropper/image-cropper.tsx` |
| Wide carousel, `object-cover` | `pahoy-front/src/pages/gig-overview.tsx:214-270` |
| Advisory-only size limit | `pahoy-backend/apps/api/src/media/service.ts:115-149` (header at line 146) |
| Declared caps | `pahoy-backend/apps/api/src/media/service.ts:24-26` (10 MiB image / 50 MiB video) |

---

## 2. Goals

1. Any ordinary photo can be used for a gig without a dimension rejection.
2. Gig images are cropped to a **wide, quality** target and displayed **without content
   loss** in a matching wide carousel.
3. The backend **authoritatively enforces the stored byte-size limit** (no dimension or
   aspect rules).
4. Profile/avatar images keep their current square behavior.

---

## 3. Gig image target (frontend) and backend limit

### 3.1 Frontend/display target (not a backend contract)

Numbers below are proposals pending approval (see OQ2–OQ3). The backend does **not**
validate any of these.

| Property | Proposed value | Notes |
| --- | --- | --- |
| Aspect ratio | **1:1 (square)** | The stored gig image is square. |
| Output (client crop) | **1280×1280**, JPEG q0.9 | Sharp when shown full-width in the rectangular preview. |
| Crop ratio | locked to 1:1 | Reposition + ratio-locked resize. |
| Preview | rectangular (`aspect-video`) | The square image is center-cropped by `object-cover`. |
| Min source | best-effort; smaller sources upscaled, not rejected | See OQ4. |
| Profile images | unchanged: square 1:1 @ 400×400 | Not part of this feature. |

### 3.2 Backend contract (the only enforced media rule)

| Property | Value | Notes |
| --- | --- | --- |
| Max stored bytes | **10 MiB** images (`image/*`), **50 MiB** video (`video/*`) | Existing intended caps; must become authoritative. |
| Enforcement | verified against the **stored object** | Must not rely on client-declared values. |
| Dimension/aspect | **not validated** | Explicit non-goal. |
| Content type | existing allow-list unchanged | `image/jpeg,png,webp,gif`, `application/pdf`, `video/mp4`, `text/plain`. |

---

## 4. Scope

**In scope**

- Frontend: remove the pre-crop dimension gate on gig screens; route every selected image
  through the cropper (non-images still rejected).
- Frontend: generalize `ImageCropper` to a **configurable aspect ratio + output size**
  (rectangular crop), locked to the target ratio. Gig: 16:9 @ 1600×900. Profile: 1:1 @ 400
  (unchanged).
- Frontend: make the gig upload placeholders reflect the wide target shape, and make the gig
  carousel display the wide image at its native ratio (no center-cropping) with good quality.
- Frontend: keep the cropper quality-bounded (no upscaling when the source allows; white
  background for alpha; bounded for very large sources).
- Backend: make the **max stored byte size authoritative** for media uploads (verify the
  actual stored object; reject oversized with the standard error envelope).
- Backend: document the limit in `docs/openapi.json` and `docs/frontend-integration.md`.
- Tests on both sides; no regressions.

**Out of scope**

- Any image **dimension or aspect** validation in the backend.
- Changing profile/avatar image behavior.
- Image editing beyond cropping (rotation, filters, free-form ratios).
- Backfilling/migrating existing gig images to the new aspect (see OQ5).
- Key-ownership validation for gig image keys: noted as a separate security gap (OQ6), not
  part of this feature unless approved.

---

## 5. User stories & acceptance criteria

### R1 — Any ordinary photo can be used (frontend)

- **AC1.1** Selecting an image outside any old range (e.g. 4032×3024) opens the cropper
  instead of showing a dimension error.
- **AC1.2** After cropping, the slot shows the wide preview and no dimension error.
- **AC1.3** The uploaded artifact is a 16:9 image at the configured output size and ≤10 MiB.
- **AC1.4** Selecting a non-image file shows `El archivo debe ser una imagen` and does not
  open the cropper.

### R2 — Rectangular, ratio-locked cropping (frontend)

- **AC2.1** `ImageCropper` accepts an aspect ratio and an output size (width × height); the
  crop rectangle is rectangular and its ratio is locked to the target.
- **AC2.2** The user can reposition the crop (drag) and resize it (locked ratio) within
  bounds.
- **AC2.3** Gig uses **16:9 @ 1600×900**; profile keeps **1:1 @ 400×400** with no visual
  change.
- **AC2.4** Cancel closes with no state change and revokes object URLs.

### R3 — Quality bounds (frontend)

- **AC3.1** For a source whose relevant dimension ≥ the output, the crop cannot produce a
  natural region smaller than the output (no upscaling).
- **AC3.2** For a source smaller than the output, the image is upscaled without rejection, or
  rejected with a clear quality message (OQ4).
- **AC3.3** Transparent PNG/WebP pixels are composited onto a **white** background before
  JPEG export (never black).
- **AC3.4** Sources ≥12 MP open and stay interactive (target: cropper usable within ~1 s).

### R4 — Wide, lossless display (frontend)

- **AC4.1** The gig carousel container matches the 16:9 target (e.g. `aspect-video`) so a
  compliant image is displayed whole.
- **AC4.2** The gig upload placeholders reflect the wide target shape.
- **AC4.3** Other gig image render sites (gig list/search card, contract list thumbnail)
  remain visually correct with 16:9 sources.
- **AC4.4** Editing an existing gig still shows existing images and uploads only new or
  changed ones.

### R5 — Backend byte-size enforcement (backend)

- **AC5.1** An upload whose **stored object** exceeds the cap is rejected authoritatively
  (image >10 MiB, video >50 MiB), not merely warned about.
- **AC5.2** Enforcement does not depend on any client-declared size; a client that ignores the
  advisory header still cannot store an oversized object.
- **AC5.3** Rejection uses the standard error envelope (`422 VALIDATION_ERROR` or the
  documented code) with a clear message.
- **AC5.4** The limit is discoverable at presign for early UX (existing
  `X-Presigned-Size-Limit`, or the request/response shape if the mechanism changes).
- **AC5.5** Valid uploads (including the 16:9/1600×900 cropped JPEG) are unaffected.
- **AC5.6** The rule is documented in `openapi.json` and `frontend-integration.md`.
- **AC5.7** No dimension or aspect validation is introduced anywhere.

### R6 — Consistency & regression

- **AC6.1** Identical crop behavior on `/gigs/new` and gig edit.
- **AC6.2** Replace/remove/order/upload-on-submit behavior is unchanged.
- **AC6.3** `npm run build`, `npm run test` (frontend), `pnpm -r typecheck`, `pnpm -r test`
  (backend) all pass; existing tests updated where shapes changed.

### R7 — Errors & edge cases

- **AC7.1** Undecodable image (corrupt, or unsupported format such as HEIC on Chrome) shows
  a clear error and no cropper.
- **AC7.2** A backend rejection surfaces to the user (and on the correct field where
  applicable) via `ApiError`.
- **AC7.3** Crop failure does not trap the UI.

---

## 6. Assumptions

1. Square remains correct for profile/avatar images; wide is gig-specific.
2. The wide 16:9 crop exists to match the carousel and improve quality; the backend does not
   care about the shape.
3. The client cropped JPEG at 1600×900 is far below 10 MiB, so valid uploads never hit the
   cap.
4. Byte-size enforcement can be implemented without a full image-processing dependency
   (e.g. signed `Content-Length` at presign, and/or verifying the stored object).
5. Presigned PUT is retained unless design decides a mechanism shift is warranted.

---

## 7. Open questions

| # | Question | Proposed default |
| --- | --- | --- |
| **OQ1–OQ3** | Gig crop shape and size | **Resolved (v4): 1:1 @ 1280×1280 square crop; rectangular preview.** |
| **OQ4** | Sources smaller than the output: upscale or reject? | **Upscale** (goal is fewer rejections). |
| **OQ5** | Existing square/undersized gig images already stored: leave as-is? | **Leave as-is**; only new crops are 1:1. |
| **OQ6** | Gig image keys are currently unvalidated strings (no ownership/shape check). Fix as part of this work? | **Out of scope now**; flag as a separate security task. |
| **OQ7** | Byte-size enforcement mechanism: sign `Content-Length` at presign, verify the stored object after PUT, or both? | **Both**: sign at presign for a hard ceiling, verify on write as backstop. |

---

## 8. Edge cases to cover

- Very large photo (e.g. 48 MP): decode time and interaction.
- Non-decodable formats (HEIC on Chrome; animated GIF first-frame behavior).
- Source smaller than the output (upscale path).
- Transparent PNG/WebP → JPEG background.
- Same file selected twice consecutively.
- Object URL revocation on replace/remove/cancel/unmount.
- Uploaded object larger than the cap (backend must reject even if the client ignored the
  advisory header).
- Retry after a failed dev-time upload (idempotency/OCC behavior unchanged).

---

## 9. Testing strategy (placeholder)

- **Frontend unit/component:** crop-to-natural math for rectangular targets; ratio lock;
  min-crop clamp; white background; output blob dimensions for 16:9 and 1:1.
- **Frontend screen:** a 4032×3024 mock opens the cropper with no error; completing a
  landscape crop sets the preview and clears errors; non-image shows the inline error.
- **Frontend visual/regression:** carousel shows the whole 16:9 image.
- **Backend integration:** an oversized stored object is rejected with the documented error;
  a valid cropped-size image is accepted; no dimension/aspect checks are applied.
- **Gates:** frontend `npm run build` + `npm run test`; backend `pnpm -r typecheck` +
  `pnpm -r test`; regenerate `openapi.json`.

---

## 10. Definition of done

- Any ordinary photo can be added to a gig without a dimension rejection, cropped to a 1:1
  target, and previewed as a rectangular center-crop in the carousel.
- The backend authoritatively enforces the stored byte-size limit; no dimension/aspect rule
  exists.
- Profile behavior is unchanged.
- Tests cover R1–R7; all build/typecheck/test gates pass.
- One commit per logical change, per repo, following the agreed workflow.

---

## 11. Sources

- `pahoy-front/src/pages/nueva-chamba-screen.tsx`, `edit-chamba-screen.tsx`,
  `gig-overview.tsx`, `profile-edit.tsx`, `complete-profile.tsx`
- `pahoy-front/src/components/application/image-cropper/image-cropper.tsx`
- `pahoy-front/src/utils/media.ts`
- `pahoy-backend/apps/api/src/media/service.ts`, `apps/api/src/routes/media.ts`
- `pahoy-backend/docs/frontend-integration.md` §8, `docs/adr/0011-media-read-path.md`
