# Pa'Hoy — Documentation

Cross-repository planning and reference docs for the Pa'Hoy platform. These live
in the **PaHoy** umbrella repository and are the shared entry point for work that
spans more than one component repo.

Per-component documentation stays in its own repository (e.g. the backend's API
contract lives in `../pahoy-backend/docs/`). This folder summarizes status and
links out — it is not a copy of the sources of truth.

## Contents

| Doc | Purpose |
| --- | --- |
| [migration-status.md](./migration-status.md) | State of the legacy → `/v1` migration across all repos, contract deltas, open gaps, environment runbook, and next actions. |

## Repositories

| Repo | Role | Status |
| --- | --- | --- |
| `pahoy-backend` | Node.js 24 + TypeScript Express API (`/v1`) + Socket.IO gateway | Rewrite complete; 2 local commits ahead of `origin/main` |
| `pahoy-front` | React 19 + Vite + Capacitor SPA | `/v1` migration complete on branch `api-migration` |
| `pahoy-infra` | AWS CDK (TypeScript) infrastructure | **Not yet updated** for the new backend runtime |
| `pahoy-landing` | Static HTML/CSS/JS landing page | **Not yet touched** |
| `PaHoy` | This umbrella repo (READMEs, presentation, assets) | READMEs still describe the legacy Django contract |

## Sources of truth

Ordered by authority for the current API contract:

1. `../pahoy-backend/docs/openapi.json` — generated from runtime Zod schemas.
2. `../pahoy-backend/docs/frontend-integration.md` — narrative + migration mapping.
3. `../pahoy-backend/docs/adr/` — decision rationale (0001–0011).

## Last updated

2026-09-17
