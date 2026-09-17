# Design — Multi-currency support

- **Feature id:** `multi-currency`
- **Depends on:** approved `requirements.md` (v2). OQ1 = **Prisma enum**, OQ8 = **update CI**.
- **Code repos:** `pahoy-backend`, `pahoy-front`.
- **Constraint:** local-dev only — **no migration files**; apply the schema with `prisma db push`.

---

## 1. Overview

```
Prisma        enum Currency { USD VES PEN }; Gig.currency; Contract.currency
   │          applied locally with `prisma db push` (no migrations)
   ▼
shared        currencySchema = z.enum(["USD","VES","PEN"]); request/response fields
   │
   ▼
API           gigs: create requires currency, update optional
   │          contracts: create inherits the gig's currency; updates cannot change it
   ▼
frontend      Currency type + currency list (label/symbol) + CurrencySelector
              formatMoney(value, currency) → "$1,500" / "Bs 1,500" / "S/ 1,500"
```

---

## 2. Data model (`packages/db/prisma/schema.prisma`)

```prisma
enum Currency {
  USD
  VES
  PEN
}

model Gig {
  // …
  price    Decimal  @db.Decimal(12, 2)
  priceType PriceType
  currency Currency @default(USD)
}

model Contract {
  // …
  price    Decimal?  @db.Decimal(12, 2)
  priceType PriceType
  currency Currency  @default(USD)
}
```

**Apply locally (no migrations):**

```bash
pnpm --filter @pahoy/db exec prisma db push        # regenerates the client too
```

Adding an enum type and NOT NULL columns **with defaults** is non-destructive, so the
existing local database is preserved (rows become `USD`). If the local DB is in an
unexpected state, it may be reset — there is no production data.

### 2.1 CI change (OQ8)

`prisma db push` cannot express two raw bits the `init` migration added by hand, so CI
must bootstrap them explicitly:

- `CREATE EXTENSION IF NOT EXISTS postgis;` / `citext;`
- `CREATE UNIQUE INDEX "uq_user_email_lower" ON "User" (lower(email::text));`

`.github/workflows/ci.yml`:

| Before | After |
| --- | --- |
| `prisma migrate deploy` | `psql "$DATABASE_URL" -c 'CREATE EXTENSION IF NOT EXISTS postgis; CREATE EXTENSION IF NOT EXISTS citext;'` → `prisma db push --skip-generate` → `psql "$DATABASE_URL" -c 'CREATE UNIQUE INDEX IF NOT EXISTS "uq_user_email_lower" ON "User" (lower(email::text));'` |
| `Migration drift check` (`prisma migrate diff --exit-code`) | **removed** |

- `psql` ships with the `ubuntu-latest` runner; PostGIS is available in the
  `postgis/postgis:16-3.4` service image.
- Add `"db:push": "prisma db push"` to `packages/db/package.json`.
- Amend **ADR 0007** with an "Amendment (local-dev stage)": migrations are paused while
  the platform is not production-ready; the schema is applied with `db push` and the
  drift gate is dropped until migrations resume.

---

## 3. Shared enums & schemas (`packages/shared`)

`enums.ts`:

```ts
export const currencySchema = z.enum(["USD", "VES", "PEN"]);
export type Currency = z.infer<typeof currencySchema>;
export const CURRENCIES: readonly Currency[] = currencySchema.options;
```

`schemas/domains.ts` — gig create:

```ts
export const gigCreateRequestSchema = z.object({
  // …
  price: z.string().regex(/^\d{1,10}(\.\d{1,2})?$/),
  priceType: z.enum(["Fixed", "Hourly"]),
  currency: currencySchema,          // required
  // …
});
```

`gigUpdateRequestSchema` derives via `.partial()`, so `currency` is optional there.

`schemas/common.ts` — contracts:

```ts
export const contractCreateRequestSchema = z.object({
  gig: uuidSchema,
  price: priceSchema.optional(),
  priceType: priceTypeSchema.optional(),
  currency: currencySchema.optional(),   // defaults to the gig's currency
});

export const contractUpdateRequestSchema = z.object({
  status: contractStatusSchema.optional(),
  price: priceSchema.optional(),
  priceType: priceTypeSchema.optional(),
  // no currency: immutable after creation
});
```

---

## 4. Responses (`schemas/responses.ts`)

Add `currency: currencySchema` to `gigResponseSchema` and `contractResponseSchema`
(and therefore to `gigRetrieveResponseSchema` and `contractListItemSchema`).

---

## 5. Backend services

### `apps/api/src/gigs/service.ts`

- `GigRow` + `toGigResponse` include `currency`.
- `create`: persist `currency: input.currency`.
- `update`: `if (input.currency !== undefined) data.currency = input.currency`.
- Search/raw SQL (`:277`): add `g.currency` to the selected columns.

### `apps/api/src/contracts/service.ts`

- Response mapper includes `currency`.
- `create` (F-CTR-3): `currency: input.currency ?? gig.currency` (the gig row is already
  loaded for price defaults).
- `update` (F-CTR-4): **no currency handling** — the field is absent from the schema and
  the service never writes it.

---

## 6. Docs

- Regenerate `docs/openapi.json` (`pnpm openapi`).
- `docs/frontend-integration.md`: add `currency` to the enum mapping table (§ around
  lines 246-247) and to the gig/contract request examples (lines 420-433); state that
  `currency` is required on gig create and contract-immutable.

---

## 6.1 Currency catalog endpoint (v3)

`GET /v1/currencies` — public, no auth.

```json
{ "data": [
  { "code": "USD", "label": "Dólar",   "symbol": "$",  "inlineName": "dólares" },
  { "code": "VES", "label": "Bolívar", "symbol": "Bs", "inlineName": "bolívares" },
  { "code": "PEN", "label": "Sol",     "symbol": "S/", "inlineName": "soles" }
] }
```

- The `Currency` Prisma enum drives the codes; `label`/`symbol`/`inlineName` are an
  exhaustive `Record<Currency, …>` catalog in `packages/shared` (a new enum value fails to
  compile until described).
- New route `apps/api/src/currencies/*` mounted under `/v1`; response schema in
  `packages/shared/src/schemas`; OpenAPI + `frontend-integration.md` updated.

---

## 7. Frontend currency model — `src/utils/currency.ts` (cache)

```ts
export interface CurrencyInfo {
    code: Currency;
    label: string;
    symbol: string;
    inlineName: string;
}

let catalog: CurrencyInfo[] | null = null;

/** Fetches and caches the backend catalog; safe to call repeatedly. */
export async function loadCurrencies(force = false): Promise<CurrencyInfo[]>;

/** Cached catalog (empty until the first load). */
export function getCurrencies(): CurrencyInfo[];

/** Helpers read the cache; USD is the fallback when a code is unknown/not loaded. */
export function currencySymbol(value: Currency | string | null | undefined): string;
export function currencyLabel(value: Currency | string | null | undefined): string;
export function currencyInlineName(value: Currency | string | null | undefined): string;
```

- **No hardcoded currency list or display strings.** A minimal USD fallback (`$`) keeps
  amounts rendering before the catalog loads or if the request fails (OQ9).
- `loadCurrencies()` is called once at app start (and by the gig screens as a safety net);
  the in-flight promise is shared so concurrent callers do not duplicate requests.

`src/types/common.ts`: add `export type Currency = "USD" | "VES" | "PEN";`

`src/types/gig.ts` and `src/types/contract.ts`: add `currency: Currency` to response
types and `currency?: Currency` to create/update payloads.

---

## 8. `formatMoney` — `src/utils/money.ts`

```ts
export function formatMoney(value: string | null | undefined, currency: Currency | string | null = "USD"): string {
    // …unchanged grouping/decimal logic…
    const symbol = currencySymbol(currency);
    const separator = /[a-zA-Z/]/.test(symbol) ? " " : ""; // "$1,500" vs "Bs 1,500" vs "S/ 1,500"
    return `${negative ? "-" : ""}${symbol}${separator}${grouped}${decimals}`;
}
```

- Default `USD` keeps the current `"$"` output for any caller that omits it.
- The symbol is resolved from the **cached catalog** (USD fallback); all call sites pass
  the entity's `currency`.

---

## 9. `CurrencySelector` + gig screens

A **compact symbol picker on the Precio field** — not a separate labelled section.
`src/components/application/currency-selector/CurrencySelector.tsx`:

```tsx
interface CurrencySelectorProps {
    value: Currency;
    onChange: (value: Currency) => void;
    disabled?: boolean;
    label?: string; // accessible group label, default "Moneda"; not rendered
}
```

- A native `<select>` dropdown (accessible name `Moneda`) with one option per **cached
  catalog** entry; the option text (and therefore the closed-field display) is the symbol
  (`$`, `Bs`, `S/`).
- Rendered as the price `Input`'s **leading addon** via a new optional
  `leadingAddon?: ReactNode` slot on the base `Input`
  (`components/base/input/input.tsx`), replacing the former static `DollarIcon` prefix.

Gig screens (`nueva-chamba-screen.tsx`, `edit-chamba-screen.tsx`):

- `const [currency, setCurrency] = useState<Currency>("USD")`.
- `<Input label="Precio" leadingAddon={<CurrencySelector … />} … />`; the separate
  `CurrencySelector` section is removed.
- Edit initializes `setCurrency(gig.currency ?? "USD")` in `fetchGig`.
- Payload includes `currency`.
- Price hint: `errors.price || errors.currency || \`En ${currencyInlineName(currency)}, por ${priceTypeUnit(priceType)}\``.
- `errors.currency` mapped from `422 details.currency` and shown in the field hint.

---

## 10. Contracts

- **Proposal modal** (`contract-proposal-modal.tsx`): add `currency: Currency` to its
  `gig` prop and render it **read-only** (e.g. a line "Moneda: Bolívar (Bs)"). The
  create request omits `currency`; the backend inherits the gig's.
- `chat-conversation.tsx` passes `gig.currency` into the modal (where it already passes
  `price`/`priceType`).
- Contract currency is never sent on update.

---

## 11. Money display sites

Pass the entity currency to `formatMoney`:

| Site | Value |
| --- | --- |
| `gig-overview.tsx` | `gig.currency` |
| `service-card.tsx` (add `currency` prop) | `currency` from `gig.currency` |
| `home-screen.tsx`, `chambas-screen.tsx`, `search.tsx` (service-card callers) | `currency={gig.currency}` |
| `contract-card.tsx` | `contract.currency` |
| `contract-detail.tsx` | `contract.currency` |
| `contracts-list.tsx` | item `currency` |
| `contract-confirmation.tsx` | `contract?.currency` |

---

## 12. Sequence flow — create a gig in VES, then a contract

```mermaid
sequenceDiagram
  participant T as Talent (create gig)
  participant API as /v1
  participant C as Client (chat)
  T->>API: POST /gigs/create { price, priceType, currency:"VES", … }
  API-->>T: gig { price, priceType, currency:"VES" }
  C->>API: POST /contracts/create { gig, price? } (+Idempotency-Key)
  API->>API: currency = input.currency ?? gig.currency   // "VES"
  API-->>C: contract { price, priceType, currency:"VES" }
  Note over API: PATCH /contracts/update never changes currency
```

---

## 13. Error handling

| Case | Behaviour |
| --- | --- |
| Unknown/missing `currency` on gig create | `422 VALIDATION_ERROR (details.currency)` |
| Unknown `currency` on gig update | `422 (details.currency)` |
| Legacy/missing currency in a response | Frontend falls back to `USD` (`$`) |
| Currency sent to contract update | Ignored (schema strips it); contract keeps its currency |
| Contract created when the gig has no currency | Gig default `USD` applies |
| Local DB drift on `db push` | Reset the local DB (no production data) |

---

## 14. Testing

**Backend**

- shared: `currencySchema` accepts `USD|VES|PEN`, rejects others; gig create requires
  `currency`.
- api integration: gig create/update persists and returns `currency`; unknown → 422;
  contract create inherits the gig currency; contract update cannot change it.

**Frontend**

- `currency.ts` helpers (symbol/label/inline name, fallback).
- `formatMoney` per currency: `$1,500`, `Bs 1,500`, `S/ 1,500`; default USD unchanged.
- `CurrencySelector` behaviour.
- create/edit: default USD, selection included in the payload, edit initializes from the
  gig.
- display sites render the entity symbol.

**Gates**

- Backend: `pnpm -r typecheck`, `pnpm -r test`, `pnpm openapi`.
- Frontend: `npm run build`, `npm run test`.
- `prisma db push` applied to the local DB before backend tests.

---

## 15. Version control

- `pahoy-backend`:
  1. `feat(db): add Currency enum and currency columns to Gig and Contract`
  2. `feat(currency): accept, persist, and return currency on gigs and contracts`
  3. `test(currency): cover persistence, contract inheritance, and validation`
  4. `ci: apply the schema with db push and drop the drift gate`
- `pahoy-front`:
  1. `feat(currency): add the currency model and symbol-aware money formatting`
  2. `feat(currency): pick a currency when creating or editing a gig`
  3. `feat(currency): render the correct symbol across money views`
- `PaHoy`: spec docs.
- Never commit secrets.

---

## 16. Risks & mitigations

| Risk | Mitigation |
| --- | --- |
| `db push` drops raw SQL (extensions, expression index) on a fresh DB. | Bootstrap them explicitly in CI before/after `db push` (§2.1). |
| `db push` on the local DB with drift. | Non-destructive for added enum/default columns; reset locally if needed. |
| CI drift gate removed reduces a safety net. | Documented as an ADR 0007 amendment; reintroduce when migrations resume. |
| Mixed currencies used in one comparison. | No price filter/sort today; contracts snapshot their currency. |
| Symbol spacing (`Bs`/`S/` vs `$`). | Centralized in `formatMoney`; covered by tests. |
| Existing USD output changes. | Default parameter keeps `"$"`; tests assert it. |

---

## 17. Decisions to confirm before tasks

| # | Decision | Proposed |
| --- | --- | --- |
| **D1** | Contract currency. | Captured from the gig on create; immutable afterwards. |
| **D2** | Gig create `currency`. | Required in the request; DB default `USD`. |
| **D3** | Proposal modal. | Read-only inherited currency (not selectable). |
| **D4** | CI. | `db push` + explicit extension/index bootstrap; drift gate removed; ADR 0007 amendment. |
| **D5** | Symbols. | `$`, `Bs`, `S/`, with a space for multi-char symbols. |
