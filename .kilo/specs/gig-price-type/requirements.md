# Requirements — Gig price type (service / hourly)

- **Feature id:** `gig-price-type`
- **Planning repo:** `PaHoy` (this doc). **Code repo:** `pahoy-front`.
- **Affected screens:** `/gigs/new` (`nueva-chamba-screen.tsx`), gig edit
  (`edit-chamba-screen.tsx`).
- **Status:** Draft — **awaiting approval (Phase 1)**.

---

## 1. Problem

Gigs can be priced **per service** (`Fixed`) or **per hour** (`Hourly`), but the
create/edit screens hardcode `Fixed`, so a talent cannot publish an hourly gig and an
existing hourly gig is silently rewritten to fixed on edit.

### Validation (backend already supports both)

| Item | Location | Result |
| --- | --- | --- |
| Enum | `pahoy-backend/packages/shared/src/enums.ts:19` | `z.enum(["Fixed", "Hourly"])` |
| Gig create schema | `packages/shared/src/schemas/domains.ts:75` | `priceType: z.enum(["Fixed","Hourly"])` (required) |
| Gig update / contract create | `packages/shared/src/schemas/common.ts:156,163` | `priceType: priceTypeSchema.optional()` |
| Persistence | `apps/api/src/gigs/service.ts:97,201` | create/update store `priceType` |
| Responses | `packages/shared/src/schemas/responses.ts:108,128` | `priceType` returned |
| OpenAPI | `docs/openapi.json` | `enum: ["Fixed","Hourly"]` |
| Frontend types | `pahoy-front/src/types/common.ts:31` | `type PriceType = "Fixed" \| "Hourly"` |

**Conclusion:** no backend change is required.

### Frontend gap

| Item | Location |
| --- | --- |
| Hardcoded const (new) | `pahoy-front/src/pages/nueva-chamba-screen.tsx:79` |
| Hardcoded const (edit) | `pahoy-front/src/pages/edit-chamba-screen.tsx:90` |
| Price hint hardcoded "por servicio" | `nueva-chamba-screen.tsx:407`, `edit-chamba-screen.tsx:475` |
| Edit never loads `priceType` from the gig | `edit-chamba-screen.tsx:123-127` |
| Existing selector pattern to reuse | `contract-proposal-modal.tsx:166-195` |

Because the edit screen sends the constant `"Fixed"` in its update payload, **editing
an hourly gig converts it to fixed** — a data bug, not just a missing UI control.

---

## 2. Scope

**In scope**

- A `Fixed` / `Hourly` selector on **both** the create and edit gig screens.
- Local state (not a const) wired into the create/update payload.
- Edit initializes the selector from the loaded gig's `priceType` (fixing the
  overwrite bug).
- Price hint reflects the selection (e.g. "por servicio" vs "por hora").
- Field-level validation/error display for `priceType` (consistent with the existing
  pattern) and mapping of a backend `422 details.priceType`.
- Tests for both screens.

**Out of scope**

- Backend/schema/OpenAPI changes (already correct).
- Changing contract price-type handling or `contract-proposal-modal`.
- Global terminology unification (`priceTypeLabel` says "Fijo"/"Por hora" in contract
  views, while gig views say "serv"/"hora") — see OQ1.
- Changing how prices are stored/displayed (amount stays a decimal string).

---

## 3. User stories & acceptance criteria

### R1 — Create a gig with a chosen price type

- **AC1.1** The create screen shows a price-type control with `Por servicio`
  (`Fixed`) and `Por hora` (`Hourly`).
- **AC1.2** The default selection is **Fixed** (preserves current behaviour).
- **AC1.3** Selecting `Hourly` and submitting sends `priceType: "Hourly"` in the
  create payload; `Fixed` sends `"Fixed"`.
- **AC1.4** The price hint reflects the selection (service vs hour).

### R2 — Edit a gig without changing its price type

- **AC2.1** The edit screen initializes the control from the loaded gig's
  `priceType`.
- **AC2.2** Saving an hourly gig without touching the control keeps `Hourly`
  (regression fix for the current overwrite).
- **AC2.3** Changing the control and saving sends the new value.

### R3 — Consistency & validation

- **AC3.1** Both screens use the same control and labels.
- **AC3.2** A backend `422` with `details.priceType` surfaces on the field.
- **AC3.3** Other screens that display `priceType` (gig overview, cards, contracts)
  continue to render correctly for both values.

### R4 — Regression

- **AC4.1** Existing create/edit tests remain green; new tests cover R1–R3.
- **AC4.2** `npm run build` and `npm run test` pass.

---

## 4. Assumptions

1. `Fixed` and `Hourly` are the only price types (`PriceType`).
2. The amount (`price`) is interpreted per the selected unit; no calculation change.
3. The control is required and always has a value, so an empty-selection error only
   matters if it is cleared (kept for parity with the existing pattern).
4. Labels follow the user's wording: "Por servicio" / "Por hora".

---

## 5. Open questions (defaults proposed)

| # | Question | Default |
| --- | --- | --- |
| **OQ1** | Terminology is inconsistent app-wide: `priceTypeLabel` = "Fijo"/"Por hora" (contracts), contract card = "por servicio"/"por hora", gig overview = "/ serv"/"/ hora". Leave as-is or align in this feature? | **Leave as-is**; use "Por servicio"/"Por hora" on the gig screens only. |
| **OQ2** | Should the create default be `Fixed` or force an explicit choice? | **Default `Fixed`** (least friction, preserves behaviour). |
| **OQ3** | Reuse the `contract-proposal-modal` markup by extracting a shared component, or copy the small block? | **Copy the small block** now; extract later if a third use appears. |

---

## 6. Edge cases

- Editing an **hourly** gig and saving unchanged → stays hourly (AC2.2).
- Editing a **fixed** gig → stays fixed.
- Switching type with an empty/whitespace price → existing price validation still
  applies; no crash.
- Backend rejects `priceType` → field error shown, form not submitted.
- Very long price with both types → unchanged validation.
- Legacy gigs with `priceType: null` from the API (if any) → default to `Fixed`.

---

## 7. Testing strategy (placeholder)

- **Create screen:** default is `Fixed`; selecting `Por hora` and submitting sends
  `priceType: "Hourly"`; hint updates.
- **Edit screen:** loads `Hourly` from the fetched gig and keeps it when saved
  unchanged; changing to `Fixed` sends `"Fixed"`.
- **Validation:** a `422 details.priceType` response surfaces on the field.
- Gates: `npm run build` + `npm run test`.

---

## 8. Definition of done

- A talent can publish and edit gigs as **per service** or **per hour**.
- Editing an existing gig never changes its price type unless explicitly changed.
- Tests cover R1–R3; build and suite pass; one commit per logical change.
