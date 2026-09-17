# Design — Gig price type (service / hourly)

- **Feature id:** `gig-price-type`
- **Depends on:** approved `requirements.md` (Phase 1), OQ1 = **align app-wide**.
- **Code repo:** `pahoy-front` only.
- **Constraint:** no backend/API change; no price-storage change.

---

## 1. Overview

Three pieces:

1. **One label model** in `utils/enums.ts` so every screen says the same thing.
2. **One selector component** reused by the gig create screen, gig edit screen, and the
   existing contract proposal modal.
3. **Wired state** in both gig screens (replacing the hardcoded const), with the edit
   screen initializing from the loaded gig.

```
utils/enums.ts
  PRICE_TYPE_LABELS = { Fixed: "Por servicio", Hourly: "Por hora" }   (full label)
  PRICE_TYPE_UNITS  = { Fixed: "servicio",     Hourly: "hora" }        (inline unit)
  priceTypeLabel(v) / priceTypeUnit(v)

components/application/price-type-selector/PriceTypeSelector.tsx   (new)
  used by: nueva-chamba, edit-chamba, contract-proposal-modal

pages
  nueva-chamba-screen  → useState<PriceType>("Fixed")
  edit-chamba-screen   → useState<PriceType>("Fixed"), set from gig.priceType on load
```

---

## 2. Label model — `src/utils/enums.ts`

```ts
/** Full label, used as a standalone value (selectors, contract details). */
export const PRICE_TYPE_LABELS: Record<PriceType, string> = {
    Fixed: "Por servicio",
    Hourly: "Por hora",
};

/** Compact unit, used inline after an amount ("100 / hora", "100 por servicio"). */
export const PRICE_TYPE_UNITS: Record<PriceType, string> = {
    Fixed: "servicio",
    Hourly: "hora",
};

export function priceTypeUnit(value: PriceType | string | null | undefined): string {
    return value ? (PRICE_TYPE_UNITS[value as PriceType] ?? value) : "";
}
```

`priceTypeLabel` stays as the lookup + fallback. This is the only source of price-type
copy.

### Alignment changes (app-wide)

| Site | Before | After |
| --- | --- | --- |
| `utils/enums.ts` `Fixed` | `"Fijo"` | `"Por servicio"` |
| `contract-proposal-modal.tsx` buttons | `"Fijo"` / `"Horas"` | selector → `"Por servicio"` / `"Por hora"` |
| `gig-overview.tsx:307` | `/ hora` / `/ serv` | `/ hora` / `/ servicio` (via `priceTypeUnit`) |
| `service-card.tsx` | `"por hora"` / `"por servicio"` | `por ${priceTypeUnit(...)}` (same output) |
| `contract-card.tsx` | `"por hora"` / `"por servicio"` | `por ${priceTypeUnit(...)}` (same output) |
| `contract-detail` / `contract-confirmation` | `Fijo` / `Por hora` | `Por servicio` / `Por hora` (via helper) |
| Gig price hints | `"En dólares, por servicio"` | `En dólares, por ${priceTypeUnit(priceType)}` |

---

## 3. `PriceTypeSelector` — `src/components/application/price-type-selector/PriceTypeSelector.tsx`

```tsx
interface PriceTypeSelectorProps {
    value: PriceType;
    onChange: (value: PriceType) => void;
    disabled?: boolean;
    error?: string;
    label?: string; // default "Tipo de precio"
}
```

- Renders a `<span>` label + two buttons (`PRICE_TYPE_LABELS`) using the existing
  styling from `contract-proposal-modal.tsx:166-195` (`bg-brand-solid` when selected,
  `ring-1 ring-primary` otherwise).
- `aria-pressed` on each button for accessibility/testing; `aria-invalid` when `error`.
- Shows `error` below the group.
- No dependency on form libraries; a controlled component.

Used in:
- `nueva-chamba-screen.tsx` (below the price input),
- `edit-chamba-screen.tsx` (below the price input),
- `contract-proposal-modal.tsx` (replaces the inline button pair).

---

## 4. Gig screens

### 4.1 Create (`nueva-chamba-screen.tsx`)

- Replace `const priceType: PriceType = "Fixed"` with
  `const [priceType, setPriceType] = useState<PriceType>("Fixed")`.
- Render `<PriceTypeSelector value={priceType} onChange={setPriceType} error={errors.priceType} />`
  after the price input.
- Price hint: `errors.price || \`En dólares, por ${priceTypeUnit(priceType)}\``.
- Payload already includes `priceType` (now the state value).
- `errors.priceType` already mapped from `422 details.priceType`.

### 4.2 Edit (`edit-chamba-screen.tsx`)

- Same state replacement.
- In `fetchGig`, add `setPriceType(gig.priceType ?? "Fixed")` (fixes the overwrite bug;
  unknown/legacy `null` falls back to `Fixed`).
- Same selector and dynamic hint.
- `errors.priceType` already mapped.

### 4.3 Contract proposal modal (`contract-proposal-modal.tsx`)

- Replace the inline button pair with `<PriceTypeSelector value={priceType} onChange={setPriceType} disabled={isSubmitting} error={errors.priceType} />`.
- Behaviour unchanged (`priceType` state already exists there).

---

## 5. Data / API

No changes. `GigCreatePayload.priceType` is required; `GigUpdatePayload` is partial;
`Gig.priceType` is already typed. The backend enum is `Fixed | Hourly`.

---

## 6. Error handling

| Case | Behaviour |
| --- | --- |
| Backend `422 details.priceType` | Surfaced via `errors.priceType` on the selector. |
| `gig.priceType` missing/unknown on edit | Falls back to `Fixed`. |
| Price empty/invalid | Existing price validation unchanged; the selector is independent. |
| Selecting the same value | No-op state set; payload unchanged. |

---

## 7. Testing

- **`utils/__tests__/enums.test.ts`**: update to `PRICE_TYPE_LABELS = { Fixed: "Por servicio", Hourly: "Por hora" }`, add `priceTypeUnit` cases (`Fixed`→`"servicio"`, `Hourly`→`"hora"`, unknown/null).
- **New `price-type-selector.test.tsx`**: renders both labels, marks the selected button (`aria-pressed`), calls `onChange` with the right value, shows an error.
- **`nueva-chamba-screen.test.tsx`**: default is `Por servicio`; selecting `Por hora` and submitting sends `priceType: "Hourly"` (mock `@/utils/gig` `createGig`); hint switches to "por hora".
- **`edit-chamba-screen.test.tsx`**: a fetched `Hourly` gig preselects `Por hora` and, saved unchanged, sends `priceType: "Hourly"` (regression); switching to `Por servicio` sends `"Fixed"`.
- **Existing tests**: `contract-card.test.tsx` ("por hora"/"por servicio") stays valid; update any that referenced `"Fijo"`.
- **Gates**: `npm run build` + `npm run test`.

---

## 8. Documentation & version control

- No backend/docs changes. Spec set lives in `PaHoy/.kilo/specs/gig-price-type/`.
- Commits (one logical change each):
  1. `feat(enums): add canonical price-type labels and units`
  2. `feat(price-type): add shared PriceTypeSelector`
  3. `feat(gigs): choose service or hourly price type on create/edit`
  4. `refactor(contracts): use the shared PriceTypeSelector`
  5. `test(gigs): cover price-type selection and the hourly-edit regression`
  (may be squashed where a change has no standalone value).
  - `PaHoy`: spec docs.

---

## 9. Risks & mitigations

| Risk | Mitigation |
| --- | --- |
| Changing `Fixed` from "Fijo" to "Por servicio" affects contract views. | Intentional (OQ1). Update `enums.test.ts`; no snapshot tests exist for those pages. |
| Extracting the selector breaks the proposal modal. | No dedicated test exists; add selector tests and keep the modal's props/behaviour identical. |
| Edit regression could be reintroduced. | Explicit test: hourly gig saved unchanged stays hourly. |
| `gig.priceType` null/legacy. | Fallback to `Fixed`. |

---

## 10. Decisions to confirm before tasks

| # | Decision | Proposed |
| --- | --- | --- |
| **D1** | Canonical copy. | Full: "Por servicio"/"Por hora"; unit: "servicio"/"hora". |
| **D2** | Share the selector vs copy the block. | **Extract** `PriceTypeSelector` and use it in all three sites. |
| **D3** | Create default. | `Fixed` ("Por servicio"). |
| **D4** | Edit null/unknown price type. | Fallback to `Fixed`. |
