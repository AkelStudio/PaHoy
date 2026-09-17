# Requirements — Multi-currency support

- **Feature id:** `multi-currency`
- **Planning repo:** `PaHoy` (this doc). **Code repos:** `pahoy-backend`, `pahoy-front`.
- **Status:** In implementation — **v3 amendment** (currency catalog served by the backend).
- **Revision notes:**
  - v1 proposed a Prisma migration defaulting existing rows to USD.
  - **v2 (2026-09-17): no migration files.** The platform is local-dev only and not
    production-ready, so `schema.prisma` is updated and applied directly to the local
    dev database with `prisma db push`; no migrations are created. Existing local data
    may be reset. See OQ8 for the CI drift gate this affects.
  - **v3 (2026-09-17): the available-currency list is served by the backend and cached by
    the client** (`GET /v1/currencies`) instead of being hardcoded in the frontend.
    Storage stays a Prisma enum; only the *list* becomes a server resource. Tasks B5/F6
    added; B4/F4/F5 unchanged.

---

## 1. Problem

Every amount is implicitly **USD**: money crosses the wire as a bare decimal string and
the UI always prefixes `"$"`. There is no currency field on any model, so a Venezuelan
or Peruvian talent cannot price in Bs or S/.

### Current state (evidence)

| Item | Location |
| --- | --- |
| `Gig.price Decimal(12,2)`, `priceType` | `pahoy-backend/packages/db/prisma/schema.prisma:117-118` |
| `Contract.price Decimal?(12,2)`, `priceType` | `schema.prisma:137-138` |
| Prisma enums (`ContractStatus`, `PriceType`) | `schema.prisma:15-27` |
| Shared enums | `pahoy-backend/packages/shared/src/enums.ts` (no currency) |
| Gig create schema | `packages/shared/src/schemas/domains.ts:68-78` (price, priceType) |
| Contract create/update schema | `packages/shared/src/schemas/common.ts:153-165` |
| Responses | `packages/shared/src/schemas/responses.ts:107-108,127-128` |
| Pricing services | `apps/api/src/gigs/service.ts`, `apps/api/src/contracts/service.ts` |
| Frontend `formatMoney` (hardcoded `"$"`) | `pahoy-front/src/utils/money.ts` |
| Frontend money types | `pahoy-front/src/types/gig.ts:12-13`, `src/types/contract.ts:9-10` |
| Money display sites | `gig-overview`, `service-card`, `contract-card`, `contract-detail`, `contracts-list`, `contract-confirmation` |
| No price filter/sort in search | confirmed — `gigs/service.ts` has no `minPrice`/`maxPrice`/price ordering |

No `currency` references exist anywhere today.

---

## 2. Goal

Let a talent choose a **currency from a list** when pricing a gig, persist it with the
gig, carry it into contracts, and render every amount with the correct symbol.

### Initial currency list

| Code | Label (UI) | Symbol |
| --- | --- | --- |
| `USD` | Dólar | `$` |
| `VES` | Bolívar | `Bs` |
| `PEN` | Sol | `S/` |

---

## 3. Scope

**In scope**

- **DB models:** a `Currency` **Prisma enum** (`USD`, `VES`, `PEN`) plus a `currency`
  field on `Gig` and `Contract` in `schema.prisma`. Applied to the **local dev
  database only** (`prisma db push`); **no migration files are created** (the platform
  is local-dev only and not yet production-ready).
- **API contract:** `currency` accepted on gig create/update and contract create;
  returned on every gig/contract response; validated against the allowed list.
- **Contract behavior:** a contract captures the gig's currency at creation.
- **Frontend:** `currency` types; a currency list (code/label/symbol); a currency
  selector on gig create and edit; `formatMoney` renders the right symbol; every money
  display site passes the entity's currency; price hints reflect the currency.
- **Docs:** `docs/openapi.json` regenerated; `docs/frontend-integration.md` updated.
- **Currency catalog:** a `GET /v1/currencies` endpoint returns each available currency's
  code, label, symbol, and inline (hint) name; the client fetches it once and caches it.
- Tests on both sides.

**Out of scope**

- FX conversion, rates, or mixing currencies in one total.
- Currency-aware search/filter/sort (there is none today; see OQ5).
- Adding more currencies beyond the three above (the model must allow it later).
- Decimal format changes (still a decimal string, 2 dp).

---

## 4. User stories & acceptance criteria

### R1 — Choose a currency when pricing a gig

- **AC1.1** Gig create and edit show a currency selector with `Dólar`, `Bolívar`,
  `Sol` (codes `USD`, `VES`, `PEN`).
- **AC1.2** New gigs default to `USD`; editing initializes from the gig's stored
  currency.
- **AC1.3** The submitted create/update payload includes `currency`; the price hint
  reflects the selection (e.g. symbol/label).
- **AC1.4** Changing currency on edit persists; contracts already created keep their
  captured currency (see AC3.2).

### R2 — Persistence & API

- **AC2.1** `Gig` and `Contract` store a `currency` (Prisma enum, default `USD`); the
  local dev database is updated via `prisma db push` — **no migration files**.
- **AC2.2** Gig and contract responses include `currency`.
- **AC2.3** Gig create requires a valid `currency`; gig update accepts `currency` as an
  optional change. An unknown/missing code is rejected `422 VALIDATION_ERROR
  (details.currency)`.
- **AC2.4** Allowed values come from one source of truth shared by validation, docs,
  and (where applicable) the client list.

### R3 — Contracts

- **AC3.1** Creating a contract without an explicit currency uses the **gig's current
  currency**.
- **AC3.2** Once created, a contract's currency is **immutable** (it is the agreed
  price basis); it is not changed by later gig edits nor by `PATCH /contracts/update`.
- **AC3.3** Contract responses (detail, list, chat cards) expose the contract currency.

### R4 — Display

- **AC4.1** `formatMoney` formats using the entity's currency symbol: `$1,500`,
  `Bs 1,500`, `S/ 1,500` (exact placement defined in design).
- **AC4.2** Every money display site passes the currency: gig overview, service card,
  contract card, contract detail, contracts list, contract confirmation.
- **AC4.3** A missing/unknown currency falls back to `USD` (`$`) so legacy data never
  renders broken.

### R5 — Regression

- **AC5.1** Existing USD behavior is unchanged for existing rows and new default gigs.
- **AC5.2** Decimal-string handling (no float arithmetic) is preserved.
- **AC5.3** Build/typecheck/tests pass on both repos; OpenAPI regenerated.

### R6 — Currency catalog from the backend

- **AC6.1** `GET /v1/currencies` returns the available currencies (initially `USD`, `VES`,
  `PEN`) with their code, label, symbol, and inline (hint) name.
- **AC6.2** The frontend fetches the catalog and **caches it** (session/module cache); the
  selector, price hints, and symbol formatting use the cached catalog. No currency list or
  display strings are hardcoded in the client.
- **AC6.3** The endpoint is public (no auth required) and stable; adding a currency is a
  backend change only.
- **AC6.4** Before the catalog loads or if it fails, the UI degrades gracefully without
  crashing (see OQ9).
- **AC6.5** The endpoint is documented in `openapi.json` and `frontend-integration.md`.

---

## 5. Assumptions

1. Only `Gig` and `Contract` carry money; no other model needs a currency.
2. Amounts stay decimal strings; currency is a separate, non-numeric attribute.
3. The three initial currencies are sufficient for launch; more may be added later
   without a data-model redesign (subject to OQ1).
4. Existing data is all USD and **local only**; it may be reset when the schema is
   pushed. There is no production data and no migration requirement.

---

## 6. Open questions (defaults proposed)

| # | Question | Default |
| --- | --- | --- |
| **OQ1** | Currency representation: **Prisma enum** `Currency { USD VES PEN }` (typed, migration to extend) vs a **`Currency` table** seeded with rows + a list endpoint (data-driven, no migration to add). | **Prisma enum** + shared Zod enum; simplest and type-safe. Frontend keeps a static list mirroring it. |
| **OQ2** | Should a contract's currency be immutable after creation? | **Yes** — captured from the gig on create, never changed by updates. |
| **OQ3** | Gig create: `currency` required in the request, or optional with server default `USD`? | **Required in the request**; DB column has a `USD` default for existing rows. |
| **OQ4** | Exact UI labels/symbols. | Label: `Dólar` / `Bolívar` / `Sol`; symbol: `$` / `Bs` / `S/`. |
| **OQ5** | Mixed-currency price filtering/sorting. | **No change** — there is no price filter/sort today; revisit if added. |
| **OQ6** | Does the contract proposal modal let the user pick a currency, or always inherit the gig's? | **Inherit and display** (read-only in the modal). |
| **OQ7** | Contract `currency` column nullability. | **Non-null with `USD` default** (price itself stays nullable). |
| **OQ8** | CI runs `prisma migrate deploy` plus a **drift gate** (`prisma migrate diff --exit-code`, `.github/workflows/ci.yml:94-105`) that will fail if `schema.prisma` diverges from migrations. With no migrations created, how should CI adapt? | **Update CI** to apply the schema with `prisma db push` and drop the drift check, matching the local-only stage; document as an ADR 0007 amendment. |
| **OQ9** | Client behavior before the catalog loads or if `GET /v1/currencies` fails. | **Small built-in fallback** (USD only) so amounts never render broken; the selector shows the fallback until the catalog arrives, then reconciles. |
| **OQ10** | Where does the hint's plural name ("dólares") come from? | **Served by the backend** in the catalog (`inlineName`), so the client holds no currency strings. |

---

## 7. Edge cases

- **Existing local rows** (gigs, contracts) → DB default `USD`; the local database may
  be reset instead (no production data).
- **Gig currency edited after contracts exist** → new contracts use the new currency;
  existing contracts keep theirs (AC3.2).
- **Contract with `price: null`** → currency still present and displayable (no amount).
- **Legacy API clients** omitting `currency` on gig create → `422` (OQ3) with a clear
  field error; documented in the integration guide.
- **Unknown currency code** in a request → `422 details.currency`.
- **Very large non-USD amounts** → `Decimal(12,2)` unchanged.
- **Symbol placement** for `Bs`/`S/` vs `$` — handled centrally in `formatMoney`.
- **Chat/contract snapshot** — existing stored contracts keep `USD`.

---

## 8. Testing strategy (placeholder)

- **Backend:** schema tests for the currency enum + request validation; gig/contract
  integration tests asserting persistence, response shape, contract inheritance, and
  immutability; any unknown code → 422.
- **Frontend:** `formatMoney` per currency (and fallback); currency selector behavior;
  create/edit payload includes `currency`; edit initializes from the gig; display sites
  render the right symbol.
- **Gates:** backend `pnpm -r typecheck` + `pnpm -r test` + `pnpm openapi`; frontend
  `npm run build` + `npm run test`.
- **Local DB:** apply `schema.prisma` with `prisma db push` and verify rows default to
  `USD`; confirm integration tests run against the new shape.

---

## 9. Definition of done

- A talent can price a gig in `USD`, `VES`, or `PEN`; the choice is stored, returned,
  inherited by contracts, and rendered with the correct symbol everywhere.
- Existing data defaults to USD; no USD behavior regresses.
- Contract currency is immutable after creation.
- The schema is applied to the local dev DB with `prisma db push`; **no migration
  files are created**.
- Docs/OpenAPI updated; tests cover R1–R5; one commit per logical change.
