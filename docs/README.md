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
| `pahoy-backend` | Node.js 24 + TypeScript Express API (`/v1`) + Socket.IO gateway | Complete and pushed (`main`); deployed to the `development` AWS environment |
| `pahoy-front` | React 19 + Vite + Capacitor SPA | `/v1` migration complete, merged to `main` and pushed; deploy workflow passes API + socket origins |
| `pahoy-infra` | AWS CDK (TypeScript) infrastructure | **Updated**: EC2 + Docker Compose + ECR + SSM SecureStrings; EB/Cognito removed |
| `pahoy-landing` | Static HTML/CSS/JS landing page | Documented (README, brand, deploy secrets); no API coupling |
| `pahoy-e2e` | Playwright + TypeScript E2E suite (front + `/v1` API) | **Paused**: local only, no remote until further notice; not in use |
| `pahoy-backend-py` | Legacy Django/DRF backend | **Frozen**: historical reference only, superseded by `pahoy-backend` |
| `PaHoy` | This umbrella repo (READMEs, presentation, assets) | READMEs updated to the Node `/v1` architecture |

## Sources of truth

Ordered by authority for the current API contract:

1. `../pahoy-backend/docs/openapi.json` — generated from runtime Zod schemas.
2. `../pahoy-backend/docs/frontend-integration.md` — narrative + migration mapping.
3. `../pahoy-backend/docs/adr/` — decision rationale (0001–0011; 0007 amended).

Infrastructure is defined in `../pahoy-infra` (constructs + `docker/` assets).

## Last updated

2026-12-22
