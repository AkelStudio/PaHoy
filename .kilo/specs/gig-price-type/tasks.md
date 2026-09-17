# Tasks — Gig price type (service / hourly)

- **Feature id:** `gig-price-type`
- **Depends on:** approved `requirements.md` + `design.md` (D2 = extract a shared selector).
- **Code repo:** `pahoy-front` only.
- **Execution rules:** one task at a time; implement → verify → propose a commit message →
  commit only after approval. Angular Conventional Commits.

---

## Summary

| # | Title | Dep |
| --- | --- | --- |
| T01 | Canonical price-type labels + units in `utils/enums.ts` | — |
| T02 | Shared `PriceTypeSelector` component | T01 |
| T03 | Create screen: price-type state + selector + dynamic hint | T02 |
| T04 | Edit screen: initialize from the gig, selector + dynamic hint | T02 |
| T05 | Contract proposal modal uses the shared selector | T02 |
| T06 | Align price-type units in gig/card/overview views | T01 |
| T07 | Verify + spec handoff | T03–T06 |

---

### T01 — Canonical labels + units
- **Files:** `src/utils/enums.ts`, `src/utils/__tests__/enums.test.ts`.
- **Steps:** `PRICE_TYPE_LABELS.Fixed` → `"Por servicio"`; add `PRICE_TYPE_UNITS`
  (`servicio`/`hora`) and `priceTypeUnit(value)`.
- **Verify:** enums tests updated and green.
- **Commit:** `feat(enums): add canonical price-type labels and units`

### T02 — `PriceTypeSelector`
- **Files:** `src/components/application/price-type-selector/PriceTypeSelector.tsx` (new),
  `.../__tests__/price-type-selector.test.tsx` (new).
- **Steps:** controlled `{ value, onChange, disabled?, error?, label? }`; two buttons from
  `PRICE_TYPE_LABELS` with the styling from `contract-proposal-modal`; `aria-pressed`,
  `aria-invalid`, error text.
- **Dep:** T01.
- **Verify:** renders both labels, marks selection, calls `onChange`, shows an error.
- **Commit:** `feat(price-type): add shared PriceTypeSelector`

### T03 — Create screen
- **Files:** `src/pages/nueva-chamba-screen.tsx`, `src/pages/nueva-chamba-screen.test.tsx`.
- **Steps:** `useState<PriceType>("Fixed")`; render the selector after the price input;
  hint `En dólares, por ${priceTypeUnit(priceType)}`; payload already carries `priceType`.
- **Dep:** T02.
- **Verify:** default `Por servicio`; selecting `Por hora` → `createGig` payload
  `priceType: "Hourly"`; hint switches.
- **Commit:** (with T04) `feat(gigs): choose service or hourly price type on create/edit`

### T04 — Edit screen
- **Files:** `src/pages/edit-chamba-screen.tsx`, `src/pages/edit-chamba-screen.test.tsx`.
- **Steps:** replace the const with state; in `fetchGig` set
  `setPriceType(gig.priceType ?? "Fixed")`; selector + dynamic hint.
- **Dep:** T02.
- **Verify:** an `Hourly` gig preselects `Por hora`; saving unchanged sends `"Hourly"`
  (regression); switching to `Por servicio` sends `"Fixed"`.

### T05 — Proposal modal uses the shared selector
- **Files:** `src/components/application/chat/contract-proposal-modal.tsx`.
- **Steps:** replace the inline button pair with `PriceTypeSelector`; behaviour unchanged.
- **Dep:** T02.
- **Verify:** existing chat tests green; build clean.
- **Commit:** `refactor(contracts): use the shared PriceTypeSelector`

### T06 — Align price-type units
- **Files:** `gig-overview.tsx`, `service-card.tsx`, `contract-card.tsx`.
- **Steps:** render the suffix through `priceTypeUnit` (`/ hora`, `/ servicio`,
  `por servicio`, `por hora`) so wording matches everywhere.
- **Dep:** T01.
- **Verify:** `contract-card.test.tsx` stays green; build + suite green.
- **Commit:** `refactor(ui): align price-type units across gig views`

### T07 — Verify + handoff
- **Steps:** `npm run build` + `npm run test`; write `HANDOFF.md`; update
  `PaHoy/docs/migration-status.md`.
- **Dep:** T03–T06.
- **Commit (PaHoy):** `docs(spec): record gig price type feature`

---

## Definition of done

- A talent can publish and edit gigs as **per service** or **per hour**.
- Editing an existing gig never changes its price type unless explicitly changed.
- Price-type wording is consistent app-wide.
- Tests cover R1–R3; build and suite pass; one commit per logical change.
