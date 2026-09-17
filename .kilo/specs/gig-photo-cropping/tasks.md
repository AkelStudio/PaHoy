# Tasks — Gig photo pipeline: square crop + byte-size limit

- **Feature id:** `gig-photo-cropping`
- **Depends on:** approved `requirements.md` (v3) + `design.md`.
- **Execution rules:** one task at a time; implement → verify → propose a commit message →
  commit only after approval. Angular Conventional Commits, one logical change per commit.
- **Repos:** `pahoy-front` (T01–T05, T08), `pahoy-backend` (T06, T07, T09), `PaHoy` (T11).
- **Ordering note:** T09 (make `size` required) lands **after** T08 (client sends `size`) so
  the running app never breaks in between. T06 is a decision spike before T07.

Legend: **Dep** = prerequisites · **Verify** = required validation before marking done.

---

## Summary

| # | Repo | Title | Dep |
| --- | --- | --- | --- |
| T01 | front | Crop presets + pure crop geometry helpers | — |
| T02 | front | `ImageCropper` rectangular, ratio-locked | T01 |
| T03 | front | Profile call sites use the square preset (no behavior change) | T02 |
| T04 | front | Gig screens: wide crop, remove dimension gate | T02 |
| T05 | front | Gig display: 16:9 carousel + placeholders | T04 |
| T12 | front | Revise gig crop to 1:1 @ 1280×1280, rectangular preview | T05 |
| T06 | back | Spike: verify signed `Content-Length` enforcement on MinIO | — |
| T07 | back | Presign accepts/validates `size`, signs `ContentLength` | T06 |
| T08 | front | `uploadFile` sends `size` at presign | T07 |
| T09 | back | Make presign `size` required + docs/OpenAPI | T08 |
| T10 | both | End-to-end smoke + full gates | T05, T09 |
| T11 | PaHoy | Spec status / handoff + version control | T10 |

---

## Phase A — Frontend crop foundation

### T01 — Crop presets + pure crop geometry
- **Goal:** One source of truth for crop targets and testable geometry.
- **Files:** `src/utils/image.ts` (new), `src/utils/__tests__/image.test.ts` (new).
- **Steps:** add `CropPreset`, `GIG_IMAGE_CROP` (16:9, 1600×900), `PROFILE_IMAGE_CROP`
  (1:1, 400×400), `CROP_OUTPUT_TYPE/QUALITY`, and the pure helpers `fitCropRect`,
  `initialCropRect`, `clampCropRect`, `toNaturalRect`.
- **Verify:** unit tests for ratio lock, bounds, min-natural (large source) and collapse
  (source smaller than output); `npm run build` + focused test green.
- **Commit:** `feat(image): add crop presets and pure crop geometry helpers`

### T02 — `ImageCropper` rectangular, ratio-locked
- **Goal:** Generalize the cropper from square to configurable aspect + output W×H.
- **Files:** `src/components/application/image-cropper/image-cropper.tsx`,
  `.../__tests__/image-cropper.test.tsx` (new).
- **Steps:** `CropRect` → `{x,y,width,height}`; add `aspect`/`outputWidth`/`outputHeight`
  props while keeping `outputSize` as a **deprecated square fallback** so the build stays
  green; viewport uses `aspectRatio`; init/drag/resize via the pure helpers; `cropImage`
  fills white then draws the natural rect to the output size; keep defaults square.
- **Verify:** component test (mock canvas `getContext`/`toBlob`) asserting 1600×900 for gig
  and 400×400 for profile, white fill before draw, and cancel behavior; build green.
- **Commit:** `feat(image-cropper): support rectangular ratio-locked cropping`
- **Note:** the deprecated `outputSize` prop is removed in T04 once no call site uses it.

### T03 — Profile call sites use the square preset
- **Goal:** Keep profile/avatar behavior identical under the new API.
- **Files:** `src/pages/profile-edit.tsx`, `src/pages/complete-profile.tsx`.
- **Steps:** replace `outputSize={400}` with `{...PROFILE_IMAGE_CROP}`.
- **Dep:** T02.
- **Verify:** `npm run build`; manual/profile upload still yields a 400×400 square; existing
  tests green.
- **Commit:** `refactor(profile): use the explicit square crop preset`

### T04 — Gig screens: wide crop, remove the dimension gate
- **Goal:** Any ordinary photo can be cropped to 16:9 without rejection.
- **Files:** `src/pages/nueva-chamba-screen.tsx`, `src/pages/edit-chamba-screen.tsx`,
  `src/pages/nueva-chamba-screen.test.tsx` (new), `src/pages/edit-chamba-screen.test.tsx`
  (new).
- **Steps:** delete `validateImageDimensions` + its call (keep the non-image guard); open the
  cropper immediately with the object URL; pass `{...GIG_IMAGE_CROP}`; `ImageUploadSlot`
  `aspect-square` → `aspect-video`; optional hint that the photo will be cropped; remove the
  now-unused deprecated `outputSize` prop from `ImageCropper`.
- **Dep:** T02.
- **Verify:** screen tests — any image opens the cropper with no dimension error; non-image
  shows the inline error; completing the crop sets the preview and clears errors; build green.
- **Commit:** `fix(gigs): crop gig photos to 16:9 instead of rejecting dimensions`

### T05 — Gig display: 16:9 carousel
- **Goal:** The cropped 16:9 image renders whole and sharp.
- **Files:** `src/pages/gig-overview.tsx`.
- **Steps:** `Carousel.Content`/`Carousel.Item` `h-56` → `aspect-video`; empty-state block
  `h-56` → `aspect-video`; verify the lightbox renders the wide image without distortion.
- **Dep:** T04.
- **Verify:** manual — a 16:9 image fills the carousel with no visible content crop; existing
  gig-overview behavior intact; build green.
- **Commit:** `fix(gigs): render gig photos in a 16:9 carousel`

---

## Phase B — Backend byte-size enforcement

### T06 — Spike: verify signed `Content-Length` enforcement on MinIO
- **Goal:** Confirm the chosen mechanism actually rejects an oversized body before doing the
  full change.
- **Files:** none committed (throwaway probe script or a temporary integration test).
- **Steps:** presign a PUT with `ContentLength` set; PUT an exact-size body (expect success),
  then a larger body (expect failure and no stored object); try MinIO and, if available, the
  AWS-style path.
- **Verify:** recorded result in the task handoff. If MinIO does **not** enforce:
  - update `design.md` §3.2/§8 to the fallback (post-upload `HeadObject` size check on
    resource write, or a presigned POST `content-length-range` policy), get design approval,
    then continue.
- **Commit:** none (decision record folded into T07/T11 docs).

### T07 — Presign accepts/validates `size`, signs `ContentLength`
- **Goal:** Server-side size validation + hard ceiling, non-breaking.
- **Files:** `packages/shared/src/schemas/common.ts`, `apps/api/src/media/service.ts`,
  `apps/api/src/media/media.integration.test.ts`; regenerate `docs/openapi.json`.
- **Steps:** add **optional** `size` (int, positive, ≤ 50 MiB schema ceiling); when present,
  reject `size > maxSizeFor(contentType)` with `422 VALIDATION_ERROR { details: { size: [...] } }`;
  set `ContentLength: size` on `PutObjectCommand` when present; when absent, keep current
  behavior. Regenerate OpenAPI.
- **Dep:** T06.
- **Verify:** integration tests — with `size`: exact-size PUT succeeds, over-cap presign 422;
  without `size`: unchanged; `pnpm -r typecheck` + `pnpm -r test` green.
- **Commit:** `feat(media): validate declared upload size and sign content-length`

### T08 — `uploadFile` sends `size`
- **Goal:** The client declares the exact blob size so the ceiling applies.
- **Files:** `src/types/media.ts`, `src/utils/media.ts`, `src/utils/__tests__/media.test.ts`.
- **Steps:** add `size: number` to `MediaPresignRequest`; send `size: file.size` in
  `uploadFile`; update tests to assert the exact size in the presign body.
- **Dep:** T07.
- **Verify:** focused tests green; `npm run build` + full suite green; a manual gig upload
  succeeds against the updated backend.
- **Commit:** `feat(media): send the upload size at presign`

### T09 — Make presign `size` required + docs
- **Goal:** Enforce the ceiling for every client; document the contract.
- **Files:** `packages/shared/src/schemas/common.ts`, `apps/api/src/media/service.ts`,
  `apps/api/src/media/media.integration.test.ts`, `docs/openapi.json`,
  `docs/frontend-integration.md` (§8).
- **Steps:** make `size` required; update integration tests (missing `size` → 422); regen
  OpenAPI; document that `size` is required, the per-type cap is authoritative, and
  body-size tampering fails at PUT.
- **Dep:** T08.
- **Verify:** tests green; `openapi.json` diff shows `size` required; guide updated;
  `pnpm -r typecheck` + `pnpm -r test` green.
- **Commit:** `feat(media): require size at presign and document the limit`

---

## Phase C — Verification

### T10 — End-to-end smoke + full gates
- **Goal:** Prove the whole path against the running stack.
- **Files:** none (verification).
- **Steps:**
  1. Live: on `/gigs/new`, select a large phone photo → cropper opens at 16:9 → confirm →
     upload → save → carousel shows the whole image.
  2. Live: presign without `size` → 422; presign over-cap → 422; PUT a larger body → rejected.
  3. Confirm profile photo upload still yields a 400×400 square.
  4. Run frontend `npm run build` + `npm run test`; backend `pnpm -r typecheck` +
     `pnpm -r test`; `pnpm openapi` produces no unexpected diff.
- **Dep:** T05, T09.
- **Verify:** all above pass; record evidence in the handoff.
- **Commit:** none.

### T11 — Spec status / handoff + version control
- **Goal:** Close the feature with documentation.
- **Files:** `PaHoy/.kilo/specs/gig-photo-cropping/HANDOFF.md` (new),
  `PaHoy/docs/migration-status.md` (link the feature).
- **Steps:** record commit map, verification evidence, and any deviations; update the docs
  index.
- **Dep:** T10.
- **Verify:** docs render; links resolve.
- **Commit:** `docs(spec): record gig photo pipeline completion`

---

## Phase D — Shape revision

### T12 — Revise gig crop to 1:1 with a rectangular preview
- **Goal:** Store gig images square while the app preview stays rectangular.
- **Files:** `src/utils/image.ts`, `src/pages/nueva-chamba-screen.tsx`,
  `src/pages/edit-chamba-screen.tsx`, and their tests.
- **Steps:** set `GIG_IMAGE_CROP` to **1:1 @ 1280×1280**; keep upload placeholders
  `aspect-square`; keep the carousel `aspect-video` (`object-cover`) so the square is
  center-cropped; update preset/cropper/screen tests.
- **Dep:** T05.
- **Verify:** focused tests + build + full suite green.
- **Commit:** `fix(gigs): crop gig photos 1:1 and preview them rectangular`

---

## Definition of done (feature)

- Any ordinary photo can be added to a gig without a dimension rejection, cropped to
  16:9 @ 1600×900, and displayed whole and sharp in the carousel.
- The backend authoritatively enforces the stored byte-size limit (10 MiB image / 50 MiB
  video); no dimension/aspect validation exists.
- Profile/avatar behavior is unchanged.
- Tests cover R1–R7; all build/typecheck/test gates pass.
- All commits follow the agreed one-change-per-commit workflow.

## Dependency graph

```
T01 ─ T02 ─┬─ T03
           └─ T04 ─ T05 ─┐
T06 ─ T07 ─── T08 ── T09 ─┴─ T10 ─ T11
```
