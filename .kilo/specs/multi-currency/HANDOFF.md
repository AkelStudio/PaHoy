# Handoff — Multi-currency support

- **Feature id:** `multi-currency`
- **Status:** complete — **B1–B5, F1–F6, V1** done; V2 records this handoff.
- **Spec:** [requirements.md](./requirements.md), [design.md](./design.md),
  [tasks.md](./tasks.md) (this folder).
- **Date:** 2026-09-17.
- **Code repos:** `pahoy-backend` (`main`), `pahoy-front` (`api-migration`).

## Outcome

- Gigs and contracts carry a `currency` (`USD` | `VES` | `PEN`); amounts stay decimal
  strings and format with the right symbol (`$1,500`, `Bs 1,500`, `S/ 1,500`).
- Gig create **requires** a currency; gig update can change it.
- A contract **captures the gig's currency at creation and keeps it** — later gig edits do
  not change an agreed price.
- The available currencies are served by **`GET /v1/currencies`** (public) and **cached by
  the client**; no currency list is hardcoded in the frontend (only a USD fallback for the
  pre-load/failure path).
- The gig create/edit price field has a compact **currency dropdown** showing the symbol.
- No migrations: the schema is applied with `prisma db push`; CI bootstraps the raw SQL and
  drops the drift gate (ADR 0007 amendment).

## Commit map

### `pahoy-backend` — `main`

| Commit | Task |
| --- | --- |
| `edc9982` | B1 `Currency` enum + columns (applied with `db push`) |
| `be041b0` | B2 accept/return currency on gigs and contracts |
| `afa97d3` | B3 CI: schema bootstrap + drop the drift gate + ADR amendment |
| `82efa75` | B5 `GET /v1/currencies` catalog endpoint |
| `8b1e474` | B4 require currency on gig create + docs/OpenAPI |

### `pahoy-front` — `api-migration`

| Commit | Task |
| --- | --- |
| `db934f8` | F1 currency model + symbol-aware `formatMoney` |
| `1e3f696` | F2 `CurrencySelector` |
| `88f5e14` | F3 currency dropdown on the price field |
| `f2940b0` | F6 load + cache the catalog from the API |
| `d6ba521` | F4 proposal modal shows the inherited currency |
| `889fdc9` | F5 symbol across money views |

## Verification (V1)

**Live smoke** (register → onboard → gig → contract, against `:4000`):

```
GET /currencies: 200 USD,VES,PEN
create gig (VES): 201 currency: VES
create contract: 201 currency: VES
update gig currency -> PEN: 200 currency: PEN
contract after gig change: 200 currency: VES   (immutable snapshot)
gig create without currency: 422 {"currency":["Required"]}
RESULT: PASS
```

**Gates**

- Backend: `pnpm -r typecheck` all `Done`; tests — config 16, shared 66, db 6, api 167,
  gateway 16; `pnpm openapi` leaves `docs/openapi.json` unchanged.
- Frontend: `npm run build` clean; `npm run test` → **265/265** (40 files).
- DB: `Currency` enum, `Gig.currency`/`Contract.currency` `NOT NULL DEFAULT 'USD'`,
  existing rows USD, `uq_user_email_lower` index and `postgis`/`citext` extensions intact.

## Decisions & deviations

- OQ1 = **Prisma enum** (storage) + a v3 **catalog endpoint** for the list; the client caches
  it. The `Record<Currency, …>` catalog is exhaustive, so a new enum value must be described.
- **No migration files** (OQ8 = update CI): `db push` locally; CI applies the schema and
  bootstraps extensions + the `lower(email)` expression index (which `db push` cannot
  express), then drops the drift gate. ADR 0007 amended.
- Finding: `prisma db push` does **not** regenerate the Prisma client in this repo (custom
  output + `prisma.config.ts`), so `db:generate` is still required; `--skip-generate` is not
  a valid Prisma 7 `db push` flag.
- Review-driven F3 revisions: labelled button group → dropdown → symbol-displaying dropdown
  (the `label` attribute had overridden the displayed symbol). The base `Input` gained a
  `leadingAddon` slot.
- USD-only fallback remains in `utils/currency.ts` (allowed by OQ9) so amounts never render
  broken before the catalog loads or on failure.

## Open items

- Nothing pushed or merged: `pahoy-backend` is ahead of `origin/main` and
  `pahoy-front@api-migration` is local.
- `pahoy-front/package-lock.json` pre-existing dependency bump left untouched.
- The proposal modal's read-only currency display has no automated test (covered manually);
  the inheritance itself is backend-tested.
