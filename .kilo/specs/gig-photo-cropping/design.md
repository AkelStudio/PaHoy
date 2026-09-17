# Design — Gig photo pipeline: square crop + byte-size limit

> **Revision v4 (2026-09-17):** the gig crop is **1:1 @ 1280×1280** and the preview is
> **rectangular** (`aspect-video`, `object-cover`). Older "wide / 16:9 / 1600×900"
> references below describe the superseded v2/v3 shape.

- **Feature id:** `gig-photo-cropping`
- **Depends on:** approved `requirements.md` (v3, 2026-09-17).
- **Code repos:** `pahoy-front`, `pahoy-backend`.
- **Constraint:** no visual redesign beyond the gig image shape; profile/avatar behavior
  unchanged.

---

## 1. Architecture overview

Two independent workstreams joined by one contract change.

```
FRONTEND (pahoy-front)
  ImageCropper (generalized: aspect + output W×H)
        │
  gig screens (nueva / edit) ── remove dimension gate, use 16:9 preset
        │
  uploadFile(blob, scope) ── POST /v1/media/presign { contentType, scope, size }
        │
  carousel / placeholders ── 16:9 display, no content loss

BACKEND (pahoy-backend)
  mediaPresignRequestSchema ── add required `size`
        │
  presignUpload ── validate size ≤ per-type cap, sign ContentLength
        │
  S3/MinIO ── signature binds the exact byte length (hard ceiling)
```

Design principles:

- **One crop component, presets per surface.** Geometry lives in `ImageCropper`; the target
  shape lives in named presets, so gig (16:9) and profile (1:1) stay consistent.
- **Pure geometry is testable.** Crop math is extracted from the component so it can be unit
  tested without a canvas.
- **The backend is authoritative for size.** The client pre-check remains for UX only.
- **Shape is not a backend contract.** The backend never inspects dimensions.

---

## 2. Frontend design

### 2.1 Crop presets — new `src/utils/image.ts`

```ts
export interface CropPreset {
    /** width / height */
    aspect: number;
    outputWidth: number;
    outputHeight: number;
}

/** Gig photos: square crop, shown as a rectangular (center-cropped) preview. */
export const GIG_IMAGE_CROP: CropPreset = { aspect: 1, outputWidth: 1280, outputHeight: 1280 };

/** Profile/avatar photos: square, unchanged behavior. */
export const PROFILE_IMAGE_CROP: CropPreset = { aspect: 1, outputWidth: 400, outputHeight: 400 };

/** Output MIME + quality for cropped images. */
export const CROP_OUTPUT_TYPE = "image/jpeg";
export const CROP_OUTPUT_QUALITY = 0.9;
```

Also export the pure geometry helpers used by the component and its tests:

```ts
export interface CropRect { x: number; y: number; width: number; height: number }

/** Max ratio-correct rectangle that fits inside a display box. */
export function fitCropRect(displayW: number, displayH: number, aspect: number): { width: number; height: number };

/** Initial centered crop (90% of the fit rectangle). */
export function initialCropRect(displayW: number, displayH: number, aspect: number): CropRect;

/** Clamp position/size, keep `aspect`, and (when possible) never go below the output in natural px. */
export function clampCropRect(
    rect: CropRect,
    displayW: number,
    displayH: number,
    aspect: number,
    minNatural: { width: number; height: number },
    scale: number,
): CropRect;

/** Convert a display rect to natural image coordinates. */
export function toNaturalRect(rect: CropRect, scale: number): CropRect;
```

### 2.2 `ImageCropper` API change

`src/components/application/image-cropper/image-cropper.tsx`:

```ts
interface ImageCropperProps {
    imageSrc: string;
    /** Target aspect (w/h). Defaults to outputWidth / outputHeight. */
    aspect?: number;
    /** Output pixel dimensions. */
    outputWidth?: number;   // default 400
    outputHeight?: number;  // default 400
    onCropComplete: (blob: Blob) => void;
    onCancel: () => void;
}
```

- **Remove** `outputSize`; update all four call sites (2 profile, 2 gig).
- `CropRect` becomes rectangular (`width`/`height`).
- Crop ratio is **locked**; resize adjusts `width` and derives `height = width / aspect`.
- Defaults keep the current square behavior for any caller that omits props.

Call sites:

| File | Before | After |
| --- | --- | --- |
| `profile-edit.tsx` | `outputSize={400}` | `{...PROFILE_IMAGE_CROP}` |
| `complete-profile.tsx` | `outputSize={400}` | `{...PROFILE_IMAGE_CROP}` |
| `nueva-chamba-screen.tsx` | `outputSize={400}` | `{...GIG_IMAGE_CROP}` |
| `edit-chamba-screen.tsx` | `outputSize={400}` | `{...GIG_IMAGE_CROP}` |

### 2.3 `ImageCropper` algorithm

1. **Fit** the source into the viewport (viewport aspect = crop aspect via
   `style={{ aspectRatio }}`), computing `scale` (display px per natural px).
2. **Init** with `initialCropRect` (centered, ratio-correct, 90% of fit).
3. **Drag** moves `x`/`y`; **resize** adjusts `width` (bottom-right handle) and derives
   `height`; both call `clampCropRect`.
4. `clampCropRect`:
   - `height = width / aspect` (always ratio-correct).
   - `maxWidth = min(displayW, displayH * aspect)`.
   - `minWidth = min(maxWidth, max(MIN_DISPLAY_PX, outputWidth / scale))` — if the source is
     too small, `minWidth` collapses to `maxWidth`, which is the upscale path (no rejection).
   - Clamp position to `[0, displayW - width] × [0, displayH - height]`.
5. **Confirm** → `toNaturalRect` → `cropImage`.

`cropImage(img, naturalRect, outputW, outputH)`:

```ts
canvas.width = outputW;
canvas.height = outputH;
ctx.fillStyle = "#ffffff";              // alpha → white, never black
ctx.fillRect(0, 0, outputW, outputH);
ctx.drawImage(
  img,
  naturalRect.x, naturalRect.y, naturalRect.width, naturalRect.height,
  0, 0, outputW, outputH,
);
// toBlob(..., CROP_OUTPUT_TYPE, CROP_OUTPUT_QUALITY)
```

### 2.4 Gig screens

`nueva-chamba-screen.tsx` and `edit-chamba-screen.tsx`:

- **Delete** `validateImageDimensions` and its call. Keep the non-image guard
  (`file.type.startsWith("image/")`).
- Open the cropper immediately with the object URL (no async dimension read).
- Pass `GIG_IMAGE_CROP` to `ImageCropper`.
- `ImageUploadSlot` stays `aspect-square`, matching the 1:1 crop target.
- Add a short hint that the image will be cropped (OQ5 v1; optional polish).

### 2.5 Gig display

`gig-overview.tsx` carousel:

| Element | Before | After |
| --- | --- | --- |
| `Carousel.Content` | `className="h-56"` | `className="aspect-video w-full"` |
| `Carousel.Item` | `className="h-56"` | `className="aspect-video"` |
| empty state | `className="h-56 rounded-2xl bg-neutral-100"` | `className="aspect-video rounded-2xl bg-neutral-100"` |

The container stays rectangular (`aspect-video`); a 1:1 image is center-cropped by
`object-cover` into that rectangle — the intended "square upload, rectangular preview".

Other render sites:

- `service-card.tsx` (`size-16` square thumbnail) and `contracts-list.tsx` keep
  `object-cover`; a 1:1 source fits the square thumbnail exactly. No change.
- Lightbox (`gig-overview` full-screen view) already renders the source; verify it shows the
  wide image without distortion.

### 2.6 Upload plumbing

`src/types/media.ts`:

```ts
export interface MediaPresignRequest {
    contentType: string;
    scope: MediaUploadScope;
    /** Exact byte size of the object to store (enables the server-side ceiling). */
    size: number;
}
```

`src/utils/media.ts` — `uploadFile` adds `size: file.size` to the presign body. All four
upload sites already funnel through `uploadFile`, so this is a single change. The existing
`MAX_UPLOAD_BYTES` client check stays for immediate UX.

---

## 3. Backend design

### 3.1 Schema — `packages/shared/src/schemas/common.ts`

```ts
const MAX_MEDIA_BYTES = 50 * 1024 * 1024; // hard schema ceiling; per-type caps in the service

export const mediaPresignRequestSchema = z.object({
    key: z.string().optional(),
    contentType: z.string().min(1),
    scope: mediaScopeSchema,
    size: z.number().int().positive().max(MAX_MEDIA_BYTES), // REQUIRED
});
```

### 3.2 Service — `apps/api/src/media/service.ts`

`presignUpload` signature gains `size`:

```ts
export async function presignUpload(
    userId: string,
    input: { key?: string; contentType: string; scope: MediaScope; size: number },
): Promise<MediaUploadRef> {
    if (!ALLOWED_CONTENT_TYPES.has(input.contentType)) throw new ValidationError({...});
    const maxSize = maxSizeFor(input.contentType);           // 10 MiB image / 50 MiB video
    if (input.size > maxSize) {
        throw new ValidationError({ size: [`must be ≤ ${maxSize} bytes for ${input.contentType}`] });
    }
    const objectKey = buildObjectKey(userId, input.scope, input.key, input.contentType);
    const command = new PutObjectCommand({
        Bucket: config.S3_BUCKET,
        Key: objectKey,
        ContentType: input.contentType,
        ContentLength: input.size,           // ← signed → hard storage ceiling
    });
    const url = await getSignedUrl(s3, command, { expiresIn: config.S3_PRESIGN_TTL });
    return {
        url,
        key: objectKey,
        headers: {
            "content-type": input.contentType,
            "x-amz-content-sha256": "UNSIGNED-PAYLOAD",
            "X-Presigned-Size-Limit": String(maxSize),
        },
    };
}
```

Notes:

- Setting `ContentLength` binds the **exact** byte length into the SigV4 signature. A client
  that sends a larger body produces a signature mismatch and the object is never stored.
- The browser sets `Content-Length` itself from the body; it must equal `file.size`, which is
  what the client sent at presign.
- The `headers` returned to the client deliberately omit `content-length` (a forbidden
  browser header); the signature match is what enforces it.

### 3.3 Contract documentation

- Regenerate `docs/openapi.json` (`pnpm openapi`).
- Update `docs/frontend-integration.md` §8: presign now takes `size`; the per-type byte cap is
  authoritative; oversized uploads are rejected and body-size tampering fails at PUT.
- `X-Presigned-Size-Limit` remains as the advisory ceiling for early UX.

### 3.4 Explicit non-goals

- No dimension, resolution, or aspect-ratio validation anywhere in the backend.
- No changes to `ALLOWED_CONTENT_TYPES` or the read path.

---

## 4. Sequence flows

### 4.1 Crop + upload (gig)

```mermaid
sequenceDiagram
  participant U as User
  participant S as Gig screen
  participant C as ImageCropper
  participant M as uploadFile
  participant API as /v1

  U->>S: pick photo (e.g. 4032x3024)
  S->>S: image type? (non-image → error, stop)
  S->>C: open with GIG_IMAGE_CROP (16:9 @ 1600x900)
  U->>C: position/resize (ratio locked)
  C->>C: canvas 1600x900, white bg, drawImage
  C-->>S: JPEG blob (~150–350 KB)
  S->>M: uploadFile(blob, "gig")
  M->>API: POST /media/presign { contentType:"image/jpeg", scope:"gig", size }
  API-->>M: { url, key, headers }    // 422 if size > cap
  M->>API: PUT url (exact bytes, no Authorization)
  M-->>S: key → payload.gigFrontImg
```

### 4.2 Oversized upload (enforcement)

```mermaid
sequenceDiagram
  participant C as Client
  participant API as /v1/media/presign
  participant S3 as S3/MinIO

  C->>API: presign { size: 12 MiB, contentType:"image/jpeg" }
  API-->>C: 422 VALIDATION_ERROR { details: { size: [...] } }
  Note over C: rejected before any bytes are sent
  C->>API: presign { size: 9 MiB }
  API-->>C: { url(signed content-length=9 MiB), key, headers }
  C->>S3: PUT url (12 MiB body)
  S3-->>C: 403 signature mismatch (body length ≠ signed)
```

---

## 5. Error handling

| Case | Where | Behavior |
| --- | --- | --- |
| Non-image selected | Gig screen | Inline `El archivo debe ser una imagen`; no cropper. |
| Undecodable image | Cropper | Close/keep usable with an error; no crash. |
| Size > cap at presign | Backend | `422 VALIDATION_ERROR`, `details.size`; flows through `ApiError`. |
| `size` missing/invalid | Backend | `422` from the schema (`size` required). |
| PUT body ≠ signed length | S3 | 403; `uploadFile` throws `Upload failed (403)` (tamper path only; client pre-check prevents normal cases). |
| Crop/canvas failure | Cropper | Keep the UI usable; surface an error. |
| Existing gig rejected on edit | Backend | Only newly provided keys are presigned; existing keys are untouched. |

---

## 6. Testing strategy

### 6.1 Frontend

- **Pure geometry** (`src/utils/__tests__/image.test.ts`): `fitCropRect`, `initialCropRect`,
  `clampCropRect` (ratio lock, bounds, min-natural when large source, collapse when small),
  `toNaturalRect`.
- **`uploadFile`** (`media.test.ts`): asserts the presign body includes the exact `size`.
- **`ImageCropper`** (component): mock `HTMLCanvasElement.prototype.getContext/toBlob`; assert
  the canvas is 1600×900 for the gig preset and 400×400 for profile, and that the white fill
  runs before `drawImage`.
- **Screens** (`nueva-chamba-screen.test.tsx`, `edit-chamba-screen.test.tsx`): selecting any
  image opens the cropper without a dimension error; a non-image shows the inline error;
  completing the crop sets the preview and clears errors.
- Keep `chambas-screen.test.tsx` green.

### 6.2 Backend

- Extend `media.integration.test.ts`:
  - presign without `size` → 422;
  - presign `size` over the per-type cap → 422 with `details.size`;
  - valid `size` → PUT with that exact body succeeds and the object is stored;
  - PUT with a larger body → rejected (S3/MinIO), object not stored.
- Keep gig integration tests green; regenerate and diff `openapi.json`.

### 6.3 Gates

- Frontend: `npm run build`, `npm run test`.
- Backend: `pnpm -r typecheck`, `pnpm -r test`, `pnpm openapi`.

---

## 7. Documentation & version control

- Docs: `pahoy-backend/docs/openapi.json` (regenerated) and
  `pahoy-backend/docs/frontend-integration.md` §8; planning docs in `PaHoy/.kilo/specs/`.
- Commits (one logical change each):
  - `pahoy-front`: (1) add crop presets + pure geometry, (2) generalize `ImageCropper`,
    (3) gig screens wide crop + remove gate, (4) gig display wide, (5) presign `size` in
    `uploadFile`, (6) tests.
  - `pahoy-backend`: (1) `size` in the presign schema + service enforcement + tests,
    (2) docs/openapi.
  - `PaHoy`: (1) this spec set.
- Never commit secrets; `.env*` stays local.

---

## 8. Risks & mitigations

| Risk | Mitigation |
| --- | --- |
| MinIO/S3 may not enforce a signed `Content-Length` as expected. | **Spike-verify** against the local MinIO during the first backend task; fallback is a post-upload `HeadObject` size check on resource write, or a presigned POST `content-length-range` policy. |
| jsdom lacks a real canvas. | Extract pure geometry; mock `getContext`/`toBlob` in component tests. |
| Profile crop regresses. | `PROFILE_IMAGE_CROP` keeps 1:1 @ 400; cover with a component test. |
| Existing square gig images look cropped in the wide carousel. | Grandfathered (OQ5); `object-cover` center-crop is acceptable; re-crop is optional. |
| Carousel library ignores aspect classes. | Verify `Carousel.Content`/`Item` with `aspect-video`; fall back to a wrapping `div` with `aspect-video`. |
| Making `size` required breaks older clients/tests. | Only `pahoy-front` consumes presign; update the integration tests and guide in the same change. |

---

## 9. Decisions to confirm before task generation

| # | Decision | Proposed |
| --- | --- | --- |
| **D1** | Presign `size` required (breaking) vs optional. | **Required** — needed for a hard storage ceiling. |
| **D2** | Enforcement mechanism. | **Signed `ContentLength`** at presign (primary), with the spike/fallback above. |
| **D3** | Cropper API. | Replace `outputSize` with `aspect` + `outputWidth`/`outputHeight`; presets per surface. |
| **D4** | Gig display. | Crop 1:1 @ 1280×1280; placeholders square; carousel rectangular (`aspect-video`); thumbnails unchanged. |
| **D5** | Key-ownership validation (OQ6). | **Out of scope** — separate security task. |
