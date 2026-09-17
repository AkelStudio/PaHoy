# Tasks — Multi-currency support

- **Feature id:** `multi-currency`
- **Depends on:** approved `requirements.md` (v2) + `design.md`.
- **Code repos:** `pahoy-backend`, `pahoy-front` (+ `PaHoy` docs).
- **Execution rules:** one task at a time; implement → verify → propose a commit message →
  commit only after approval. Angular Conventional Commits, one logical change each.
- **Rollout note:** `currency` is added **optional with a USD default** (B2), the client
  starts sending it (F3), then it becomes **required** on gig create (B4) — so the running
  app is never broken between commits.
- **v3 ordering:** the catalog endpoint (B5) and the client cache (F6) land **before** B4,
  F4, and F5, so no currency list or display strings remain hardcoded when the rest of the
  UI starts rendering currencies.

---

## Summary

| # | Repo | Title | Dep |
| --- | --- | --- | --- |
| B1 | back | `Currency` enum + columns, applied with `db push` | — |
| B2 | back | Accept/return `currency` (optional, USD default) | B1 |
| B3 | back | CI: schema bootstrap + drop the drift gate + ADR amendment | B1 |
| F1 | front | Currency type, `utils/currency.ts`, symbol-aware `formatMoney` | — |
| F2 | front | `CurrencySelector` component | F1 |
| F3 | front | Gig create/edit: currency state, selector, payload, hint | F2, B2 |
| B4 | back | Require `currency` on gig create + docs/OpenAPI | F3 |
| B5 | back | `GET /v1/currencies` catalog endpoint | B2 |
| F4 | front | Proposal modal shows the inherited currency (read-only) | F1, B2 |
| F5 | front | Pass currency to every money display site | F1, B2 |
| F6 | front | Fetch + cache the catalog; use it in the selector, hints, formatting | B5, F3 |
| V1 | both | End-to-end smoke + full gates | B4, F3–F5 |
| V2 | PaHoy | Spec handoff + version control | V1 |

---

## Backend

### B1 — Prisma enum + columns (local `db push`)
- **Files:** `packages/db/prisma/schema.prisma`.
- **Steps:** add `enum Currency { USD VES PEN }`; `Gig.currency Currency @default(USD)`;
  `Contract.currency Currency @default(USD)`; apply with
  `pnpm --filter @pahoy/db exec prisma db push` (regenerates the client).
- **Verify:** push succeeds without data loss; existing rows read back `USD`; restart the
  dev API so it loads the regenerated client.
- **Commit:** `feat(db): add Currency enum and currency columns to Gig and Contract`

### B2 — API accepts/returns currency (non-breaking)
- **Files:** `packages/shared/src/enums.ts`, `schemas/domains.ts`, `schemas/common.ts`,
  `schemas/responses.ts` + their tests; `apps/api/src/gigs/service.ts`,
  `apps/api/src/contracts/service.ts` + integration tests; `docs/openapi.json`.
- **Steps:** `currencySchema`; gig create `currency` **optional** (server default `USD`);
  gig update optional; contract create optional (defaults to the gig's); contract update
  never writes currency; map `currency` into gig/contract responses and the search SQL.
- **Dep:** B1.
- **Verify:** shared + api tests green (persistence, contract inheritance, unknown → 422);
  `pnpm -r typecheck`; OpenAPI regenerated.
- **Commit:** `feat(currency): accept and return currency on gigs and contracts`

### B3 — CI applies the schema with `db push`
- **Files:** `.github/workflows/ci.yml`, `packages/db/package.json`,
  `docs/adr/0007-deferred-migrations.md`.
- **Steps:** replace `prisma migrate deploy` with
  `CREATE EXTENSION postgis/citext` → `prisma db push --skip-generate` → recreate
  `uq_user_email_lower`; remove the drift-check step; add `db:push` script; append the
  ADR 0007 amendment.
- **Dep:** B1.
- **Verify:** workflow syntax valid; a fresh local reset + `db push` + bootstrap yields a
  working schema (geo/email tests pass).
- **Commit:** `ci: apply the schema with db push and drop the drift gate`

### B4 — Require currency on gig create
- **Files:** `packages/shared/src/schemas/domains.ts` + tests,
  `apps/api/src/gigs/gigs.integration.test.ts`, `docs/openapi.json`,
  `docs/frontend-integration.md`.
- **Steps:** make gig create `currency` required; document it (and contract
  immutability) in the guide.
- **Dep:** F3 (the client must send it first).
- **Verify:** missing currency → 422 `details.currency`; tests + OpenAPI green.
- **Commit:** `feat(currency): require currency on gig create and document it`

### B5 — Currency catalog endpoint (v3)
- **Files:** `packages/shared/src/schemas/responses.ts` (catalog schema),
  `apps/api/src/currencies/*` (new route + service), router registration,
  `apps/api/src/currencies/*.test.ts`, `docs/openapi.json`,
  `docs/frontend-integration.md`.
- **Steps:** expose `GET /v1/currencies` (public) returning
  `{ data: [{ code, label, symbol, inlineName }] }` from an exhaustive
  `Record<Currency, …>` catalog; document it.
- **Dep:** B2.
- **Verify:** endpoint returns the three currencies; response validates against the shared
  schema; OpenAPI + guide updated.
- **Commit:** `feat(currency): expose the available currencies endpoint`

---

## Frontend

### F1 — Currency model + money formatting
- **Files:** `src/types/common.ts`, `src/types/gig.ts`, `src/types/contract.ts`,
  `src/utils/currency.ts` (new), `src/utils/money.ts`, `src/utils/__tests__/money.test.ts`,
  `src/utils/__tests__/currency.test.ts` (new).
- **Steps:** `Currency` type; labels/symbols/inline names; `formatMoney(value, currency)`
  with `$1,500` / `Bs 1,500` / `S/ 1,500` and a USD default; add `currency` to the gig and
  contract types/payloads.
- **Verify:** unit tests for each symbol + USD default unchanged.
- **Commit:** `feat(currency): add the currency model and symbol-aware money formatting`

### F2 — `CurrencySelector`
- **Files:** `src/components/application/currency-selector/CurrencySelector.tsx` (new) +
  `__tests__/currency-selector.test.tsx` (new).
- **Steps:** 3-option controlled selector (`Dólar ($)`, `Bolívar (Bs)`, `Sol (S/)`) with
  label/disabled/error; same styling as `PriceTypeSelector`.
- **Dep:** F1.
- **Verify:** selection, `onChange`, disabled, error.
- **Commit:** `feat(currency): add the CurrencySelector component`

### F3 — Pick a currency on gig create/edit
- **Files:** `nueva-chamba-screen.tsx`, `edit-chamba-screen.tsx` + their tests.
- **Steps:** `currency` state (default `USD`); render the selector; edit initializes from
  `gig.currency`; payload includes `currency`; hint
  `En ${currencyInlineName(currency)}, por ${priceTypeUnit(priceType)}`; map
  `errors.currency`.
- **Dep:** F2, B2.
- **Verify:** default USD; selecting `Bolívar` → payload `currency: "VES"`; edit loads the
  gig's currency; hint updates.
- **Commit:** `feat(currency): pick a currency when creating or editing a gig`

### F4 — Proposal modal inherits the currency
- **Files:** `contract-proposal-modal.tsx`, `chat-conversation.tsx` (+ any modal test).
- **Steps:** add `currency` to the modal's `gig` prop and render it read-only; pass
  `gig.currency` from the conversation. Do not send currency on create.
- **Dep:** F1, B2.
- **Verify:** modal shows the gig's currency; create request unchanged.
- **Commit:** `feat(currency): show the inherited currency in the proposal modal`

### F5 — Symbol across money views
- **Files:** `gig-overview.tsx`, `service-card.tsx` (+ `home-screen`, `chambas-screen`,
  `search` callers), `contract-card.tsx`, `contract-detail.tsx`, `contracts-list.tsx`,
  `contract-confirmation.tsx`.
- **Steps:** pass the entity `currency` to `formatMoney`; add a `currency` prop to
  `service-card`.
- **Dep:** F1, B2.
- **Verify:** each view renders the right symbol for USD/VES/PEN; USD unchanged.
- **Commit:** `feat(currency): render the correct symbol across money views`

### F6 — Client currency catalog cache (v3)
- **Files:** `src/utils/currency.ts` (refactor to fetch + cache),
  `src/utils/__tests__/currency.test.ts`, `src/api`/app bootstrap to call
  `loadCurrencies()`, `CurrencySelector` + test, `money.ts` + test.
- **Steps:** replace the static list/maps with a module-level cache fed by
  `GET /v1/currencies`; `getCurrencies()`/`currencySymbol()`/`currencyLabel()`/
  `currencyInlineName()` read the cache with a USD fallback; the selector renders the cached
  list; share the in-flight promise so concurrent callers make one request.
- **Dep:** B5, F3.
- **Verify:** selector/formatting/hints come from the cached catalog; a loader mock serves
  the three currencies; USD fallback holds before load and on failure; no currency strings
  remain hardcoded in `src/`.
- **Commit:** `feat(currency): load and cache the currency catalog from the API`

---

## Verification & close-out

### V1 — End-to-end smoke + gates
- Live: create a gig in `Bolívar` → gig overview shows `Bs`; create a contract from chat →
  contract inherits `Bs`; edit the gig's currency → the existing contract keeps `Bs`.
- Gates: frontend `npm run build` + `npm run test`; backend `pnpm -r typecheck` +
  `pnpm -r test`; `pnpm openapi` clean.
- **Commit:** none.

### V2 — Spec handoff
- **Files:** `PaHoy/.kilo/specs/multi-currency/HANDOFF.md`,
  `PaHoy/docs/migration-status.md`.
- **Commit (PaHoy):** `docs(spec): record multi-currency feature`

---

## Definition of done

- Gigs can be priced in `USD`/`VES`/`PEN`; the choice is stored, returned, and rendered
  with the correct symbol.
- Contracts capture the gig's currency at creation and never change it.
- Existing data/behaviour defaults to USD; USD output is unchanged.
- Schema applied with `db push` (no migrations); CI bootstraps raw SQL and drops the drift
  gate; ADR 0007 amended.
- Tests cover R1–R5; all gates green; one commit per logical change.
