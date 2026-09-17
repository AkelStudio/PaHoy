# Handoff — Gig price type (service / hourly)

- **Feature id:** `gig-price-type`
- **Status:** complete — **T01–T06 done**; T07 records this handoff.
- **Spec:** [requirements.md](./requirements.md), [design.md](./design.md),
  [tasks.md](./tasks.md) (this folder).
- **Date:** 2026-09-17.
- **Code repo:** `pahoy-front` (branch `api-migration`) — **frontend only**.

## Outcome

- The gig **create** and **edit** screens expose a **Por servicio** (`Fixed`) /
  **Por hora** (`Hourly`) selector; the value flows into the create/update payload.
- **Regression fixed:** the edit screen now initializes the selector from the loaded
  gig, so saving an hourly gig no longer rewrites it to `Fixed`.
- **Canonical copy app-wide:** `PRICE_TYPE_LABELS` (`Por servicio` / `Por hora`) and
  `PRICE_TYPE_UNITS` (`servicio` / `hora`); the gig overview now reads `/ servicio`
  (was `/ serv`).
- One shared `PriceTypeSelector` is used by create, edit, and the contract proposal
  modal (which previously had its own `Fijo`/`Horas` buttons).
- **No backend change:** verified `/v1` already accepts `Fixed | Hourly` (create
  schema required, update optional, responses and OpenAPI expose it).

## Commit map — `pahoy-front` @ `api-migration`

| Commit | Task |
| --- | --- |
| `e5163cb` | T01 canonical labels + units (`utils/enums.ts`) |
| `d351ad7` | T02 shared `PriceTypeSelector` |
| `5cec297` | T03 create screen: selector + dynamic hint |
| `284be13` | T04 edit screen + hourly-overwrite regression fix |
| `ae56fd8` | T05 contract proposal modal uses the shared selector |
| `a9eaeca` | T06 align inline price units across gig views |

## Verification (T07)

- `npm run build` → clean (`built in 674ms`).
- `npm run test` → **249/249** (37 files).
- Focused price-type tests (enums, selector, create, edit) → **19/19**.

## Decisions

- Copy: full `Por servicio` / `Por hora`; inline unit `servicio` / `hora` (OQ1 =
  align app-wide, done).
- Create default `Fixed`; edit falls back to `Fixed` when the API value is missing or
  unknown.
- Shared selector extracted (D2) rather than duplicating markup.
- T03 and T04 were split into separate commits (the plan grouped them) for atomicity.

## Notes / open

- Nothing pushed or merged; `pahoy-front@api-migration` remains local.
- `pahoy-front/package-lock.json` pre-existing dependency bump left untouched.
- Contract views now label `Fixed` as `Por servicio` (intentional, per OQ1).
