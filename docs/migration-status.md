# Legacy → `/v1` migration — status and findings

**Last updated:** 2026-12-22
**Scope:** all Pa'Hoy repositories. Sources of truth are listed at the end.

---

## 1. Summary

The platform migration from the original **Django/DRF** backend to the rewritten
**Node.js 24 + TypeScript** backend is **complete end to end** (ADR 0005 drops DRF
compatibility). The backend rewrite, the `pahoy-front` client migration, and the
`pahoy-infra` rewrite are verified locally, and the umbrella/component READMEs now
describe the new architecture.

- **Infrastructure:** `pahoy-infra` provisions the Node runtime — a single EC2
  host running nginx + api + gateway + redis via Docker Compose, images in ECR,
  runtime secrets in SSM SecureStrings, private S3 media, RDS PostgreSQL/PostGIS.
  Elastic Beanstalk and Cognito are removed.
- **Docs:** `PaHoy/README.md`, `PaHoy/README-ES.md` and the component READMEs
  describe the `/v1` API and the EC2 + Docker Compose topology.
- **Deploy:** backend images are built and pushed to ECR on `main`, then the host
  is updated over SSM RunCommand; frontend/landing sync to S3 + CloudFront.

### Contract shift at a glance

| Area | Legacy | Now (`/v1`) |
| --- | --- | --- |
| Path prefix | `/api/...` | `/v1/...` |
| Trailing slash | required | none |
| Path params | `{skill_id}` | `:skillId` (camelCase) |
| Fields | `snake_case` | `camelCase` |
| Auth header | `Authorization: Token <t>` | `Authorization: Bearer <accessToken>` |
| Session | one long-lived token | access (~15 m) + rotating refresh (~7 d) |
| Login response | `{ token, user }` | `{ accessToken, refreshToken, user }` / `{ requires2fa, tempToken }` |
| Pagination | `{ count, next, previous, results }` | `{ data, meta: { page, pageSize, total, totalPages } }` |
| Chat messages | page number | cursor `{ data, meta: { nextCursor } }` + `?afterId=` |
| Errors | `{ detail }` / `{ field: [..] }` | `{ error: { code, message, details?, currentVersion?, requestId? } }` |
| Money | JSON number | string (`"1500"`) |
| Location | GeoJSON Point | `[longitude, latitude]` tuple or `null` |
| Enums | Spanish (`Fijo`, `Activa`) | English (`Fixed`, `Active`, `Proposal`, …) |
| Concurrency | none | `ETag` + `If-Match` (428/400/412) |
| Idempotency | none | `Idempotency-Key` on key mutations; `messageId` for messages |
| Media upload | multipart | presigned PUT (`POST /media/presign`) |
| Media read | direct/S3 | `GET /v1/media/<key>` → 302 presigned GET (ADR 0011) |
| 2FA | — | TOTP (`requires2fa` → `/auth/totp/verify`) |
| Realtime | — | Socket.IO gateway (`/socket.io`) |

Two response-shape removals to design around:

- **`ChatRoom`** is minimal (`id, name, gigId, clientUserId, isActive, createdAt,
  updatedAt`). `participants`, `participant_names`, `last_message` are gone.
- **`Contract`** no longer returns `client_username`/`talent_username`; list items
  expose `counterpartyName`, `counterpartyVerified`, `counterpartyProfilePic`.

---

## 1a. Active feature work

### Gig photo pipeline: wide crop + byte-size limit (2026-09-17)

Spec: [`.kilo/specs/gig-photo-cropping/`](../.kilo/specs/gig-photo-cropping/)
(requirements / design / tasks / HANDOFF). Status: **implementation complete
(T01–T10)**, handoff recorded.

- **Frontend (`pahoy-front`, now on `main`):** gig photos crop to
  **1:1 @ 1280×1280** via a generalized ratio-locked `ImageCropper`; the 400–2000 px
  rejection gate is removed; upload placeholders are square and the gig carousel is
  rectangular (`aspect-video`, center-cropped preview); `uploadFile` sends `size` at
  presign. Profile/avatar stays square **1:1 @ 400×400**.
- **Backend (`pahoy-backend`, `main`):** `POST /v1/media/presign` **requires** an
  exact `size`, rejects over-cap uploads (10 MiB image/doc, 50 MiB video) with `422`,
  and signs `Content-Length` into the presigned PUT so an oversized body cannot be
  stored (verified against MinIO).
- **No image dimension/aspect contract** exists in the backend — intentional.

### Gig price type: service / hourly (2026-09-17)

Spec: [`.kilo/specs/gig-price-type/`](../.kilo/specs/gig-price-type/). Status:
**complete (T01–T06)**, frontend-only.

- Create/edit gig screens now offer a **Por servicio** (`Fixed`) / **Por hora**
  (`Hourly`) selector (shared `PriceTypeSelector`), also used by the contract
  proposal modal.
- Editing initializes from the gig's `priceType`; fixes a regression where saving an
  hourly gig overwrote it to `Fixed`.
- Canonical copy app-wide: `Por servicio` / `Por hora`; inline units
  `servicio` / `hora`.
- Backend validated: `/v1` already accepts `Fixed | Hourly` (create required, update
  optional) — **no backend change**.

### Multi-currency: USD / VES / PEN (2026-09-17)

Spec: [`.kilo/specs/multi-currency/`](../.kilo/specs/multi-currency/). Status:
**complete (B1–B5, F1–F6)**, cross-repo.

- `Gig`/`Contract` carry `currency`; gig create requires it; a contract captures the gig's
  currency and never changes it.
- `GET /v1/currencies` (public) serves the catalog; the client fetches and caches it (only a
  USD fallback remains in the client). Gig create/edit has a symbol currency dropdown.
- Applied with **`prisma db push` (no migrations)**; CI bootstraps extensions + the
  `lower(email)` index and drops the drift gate (ADR 0007 amendment).

---

## 2. Repository status

### 2.1 `pahoy-backend` — complete, deployed to dev

- Branch `main`, pushed (`a4496a9`, 2026-09-18) including the full `/v1`
  implementation and the CD workflow.
- Implementation complete (T01–T27): api + gateway + `packages/{db,shared,config}`,
  Docker Compose stack, CI, docs, ADRs 0001–0011, OpenAPI generated from Zod.
- Runtime: Express 4 + Zod, Prisma 7 + PostGIS, Redis (Socket.IO adapter), S3
  presigned PUT (MinIO in dev, private S3 in AWS), JWT + TOTP, Vitest + supertest.
- Schema is applied with **`prisma db push`** (ADR 0007 amendment); the `init`
  migration is history only and CI no longer applies it.
- CD: `.github/workflows/deploy.yml` builds `infra/Dockerfile.{api,gateway}`,
  pushes to ECR, and updates the host via SSM RunCommand.

### 2.2 `pahoy-front` — `/v1` migration complete

- Branch **`main`**, pushed (`2ff5a76`, 2026-09-18); the `api-migration` branch
  was merged and is kept only as history. Working tree clean.
- Progress **T01–T24 complete** plus the post-T24 media-read follow-up.
- Verification: `npm run build` clean; `npm run test` **30 files / 208 tests**;
  Capacitor debug APK builds; live smoke probe passed (register → onboarding →
  location OCC → gig CRUD → contract create/accept → password change → logout).
- Deploy workflow now passes `VITE_SOCKET_URL` and `VITE_API_PREFIX` in addition to
  `VITE_API_URL`.
- Spec set lives in `pahoy-front/.kilo/specs/pahoy-front-v1-migration/`
  (`requirements.md`, `design.md`, `tasks.md`, `environment.md`, `HANDOFF.md`).
- Audit result: no legacy `/api`, `Authorization: Token`, `fromGeoJSON`,
  `apiMultipart`, `validateToken`, or `gig_secong_img` markers remain in `src/`.
- Merged to `main` and pushed to `origin` (2026-09-18).

**Phase/task map**

| Phase | Tasks | Outcome |
| --- | --- | --- |
| 0 — Foundations | T01–T03 | Config/env/deps, access+refresh session store with single-flight refresh, `/v1` transport + media/ids utils |
| 1 — Auth & account | T04–T07, T05B | Token-pair login/signup, 2FA interrupt, full TOTP settings UI, account actions, OCC location |
| 2 — Types & reads | T08–T12 | camelCase models, profile/home, gigs, chat rooms, reviews |
| 3 — Writes | T13–T17 | Presigned media, profile/gig writes with OCC, idempotent contract create/accept |
| 4 — Realtime & chat | T18–T21 | Socket.IO client, cursor messages, chat wiring, contracts list/detail |
| 5 — Cleanup & verify | T22–T24 | Legacy adapters removed, tests green, Capacitor build + smoke + docs |

### 2.3 `pahoy-infra` — redesigned and deployed

- Branch `main`, pushed (`dfe4ea8`, 2026-09-18).
- AWS CDK (TypeScript) now provisions: CloudFront + S3 (landing + SPA), a single
  EC2 `t3.micro` AL2023 host running Docker Compose (nginx → api + gateway + redis),
  ECR (`pahoy-api` / `pahoy-gateway`), RDS PostgreSQL/PostGIS, private S3 media,
  SSM SecureStrings, GitHub OIDC deploy roles, and billing alarms.
- Elastic Beanstalk and Cognito constructs are deleted; the API CloudFront
  distribution fronts the stable `origin.pahoy.online` EIP.
- Host hardening: no SSH (SSM Session Manager), IMDSv2 required, ingress `:80` only
  from the CloudFront origin-facing prefix list, 2 GiB swap, self-healing
  `pahoy-compose.service`.

### 2.4 `pahoy-landing` — documented

- Branch `main`, clean. Static `index.html` + `main.js` + `styles.css`.
- Added `README.md` (structure, local preview, deploy workflow + secrets) referencing
  `BRAND.md`.
- Only external link is `https://app.pahoy.online`; **no API coupling**, so the
  migration has no direct code impact (content/branding review only).

### 2.5 `PaHoy` (this repo) — umbrella/docs updated

- `README.md` / `README-ES.md` now document the Node `/v1` + Socket.IO architecture,
  the EC2 + Docker Compose topology, the `/v1` endpoint groups, and the new CI/CD.
- `docs/` refreshed with current repo status and next actions.
- The 2026-09-17/18 divergence with `origin/main` (7 ahead / 2 behind, both sides
  rewriting the READMEs) was resolved 2026-12-22 keeping the local Node `/v1` READMEs.

### 2.6 `pahoy-e2e` — paused, local only

- Playwright suite (foundation/auth/onboarding/TOTP committed, profile Suite E
  committed locally 2026-12-22). **No remote and no GitHub repo until further notice**;
  not yet in use, off the critical path. Its `docs/` references are kept minimal while paused.

### 2.7 `pahoy-backend-py` — legacy (frozen)

- Original Django/DRF backend (`7694381`, 2026-07-27), kept only as historical
  reference. No dependency updates, no features; the Node backend in §2.1 supersedes it.

---

## 3. Contract essentials for implementers

Distilled from `frontend-integration.md`; not a substitute for it.

### Auth

- `POST /v1/auth/register` → `201 { accessToken, refreshToken, user }`.
- `POST /v1/auth/login` → `200 { accessToken, refreshToken, user }` **or**
  `{ requires2fa: true, tempToken }` (tempToken is single-use, never a Bearer token).
- `POST /v1/auth/totp/verify { tempToken, code | recoveryCode }` → token pair.
- `POST /v1/auth/refresh { refreshToken }` → rotated pair. **Persist the new
  refresh token**; re-presenting a rotated token after the grace window revokes the
  whole family (401 → route to login).
- `POST /v1/auth/logout { refreshToken }` → 204.
- Account: `/auth/user`, `/auth/change-email`, `/auth/change-password` (revokes all
  sessions), `/auth/delete-account`, `/auth/update-location` (+`If-Match`),
  `/auth/totp/{setup,confirm,disable,recovery}`.

### Collections

- Lists: `{ data, meta }`, `?page=&pageSize=` (pageSize clamped to 100, default 20).
- Chat messages: cursor `{ data, meta: { nextCursor } }`, `?afterId=&pageSize=`;
  `nextCursor: null` means no older history.

### Errors

| Status | Code | Client action |
| --- | --- | --- |
| 400 | `BAD_REQUEST` | Fix payload |
| 401 | `UNAUTHORIZED` | Refresh once; else log out |
| 403 | `FORBIDDEN` | Not allowed; don't retry |
| 404 | `NOT_FOUND` | Missing resource or malformed id |
| 409 | `CONFLICT` | Illegal transition / idempotency mismatch / duplicate |
| 412 | `PRECONDITION_FAILED` | Stale `If-Match`; re-read via `currentVersion`, retry |
| 422 | `VALIDATION_ERROR` | Map `details` to form fields |
| 428 | `PRECONDITION_REQUIRED` | `If-Match` missing; send it |
| 429 | `RATE_LIMITED` | Back off (auth/TOTP) |

Surface `requestId` in bug reports.

### OCC and idempotency

- Versioned aggregates: Profile, Skill, Gig, Contract, Review, User location.
- Writes send `If-Match` (number, `v3`, or quoted ETag); read `body.version`/`ETag`.
- `Idempotency-Key` on `POST /contracts/create`, `PATCH /contracts/accept/:id`,
  `POST /chat/rooms/create`, `POST /chat/rooms/:id/messages`. Same key + same body
  replays; same key + different body → 409. Chat messages also accept a client
  `messageId` for at-least-once dedupe.

### Media

- Upload: `POST /v1/media/presign { contentType, scope }` → `{ url, key, headers }`
  → `PUT` bytes to `url` with exactly those headers and **no** Authorization →
  send `key` in the resource payload.
- Read: `GET /v1/media/<key>` → 302 to a short-lived presigned URL. `profile`/`gig`
  are public (`<img>` works); `message` requires `Bearer`. Never construct S3 URLs
  or prepend your own origin.

### Realtime (Socket.IO gateway)

- Connect with `auth: { token: accessToken }`, `transports: ["websocket"]`; refresh
  over REST on `connect_error`, then reconnect.
- C→S (ack-based): `room:join`, `room:leave`, `message:send`, `typing:start`,
  `typing:stop`. S→C: `message:new`, `typing:start|stop`, `presence:update`.
- REST and socket sends share the store; a REST send also fans out `message:new`.

---

## 4. Open gaps and decisions

| ID | Gap | Status / default |
| --- | --- | --- |
| OQ-F7 | Contract update/delete and delete-gig helpers exist at the API level but are not surfaced in the UI; contract-detail cancel button is inert. | Decide if product wants it. |
| OQ-F9 | No backend endpoint/field reports whether TOTP is enabled. | Frontend keeps a local `totpEnabled` hint updated on confirm/disable. |
| OQ-F8 | Refresh-token storage hardening (Capacitor Secure Storage). | Follow-up; `localStorage` for parity. |
| — | `GET /gigs/search` returns 422 when the caller has no location. | Home screen shows empty state until a location is set. |
| — | Gig image clearing sends `""` (update schema accepts strings, not null). | Known behavior. |
| — | GitHub Actions secrets must be filled from infra outputs before the first CD run. | See §5.1. |

---

## 5. Environment runbook

### 5.1 AWS (`development`)

Fill the repository secrets from the `pahoy-infra` stack outputs:

| Repo | Secret | Output |
| --- | --- | --- |
| `pahoy-backend` | `AWS_ROLE_ARN`, `AWS_REGION`, `PAHOY_API_ECR_URI`, `PAHOY_GATEWAY_ECR_URI`, `PAHOY_INSTANCE_ID` | `PaHoyGitHubActionsRoleArn`, `PaHoyAwsRegion`, `PaHoyApiEcrUri`, `PaHoyGatewayEcrUri`, `PaHoyInstanceId` |
| `pahoy-front` | `AWS_ROLE_ARN`, `S3_BUCKET`, `CLOUDFRONT_DISTRIBUTION_ID`, `VITE_API_URL`, `VITE_SOCKET_URL` | `PaHoyGitHubActionsFrontendRoleArn`, `PaHoySpaBucketName`, `PaHoyCloudFrontDistributionId`, `https://api.pahoy.online` (both URLs) |
| `pahoy-landing` | `AWS_LANDING_ROLE_ARN`, `LANDING_BUCKET_NAME`, `LANDING_CLOUDFRONT_ID` | `PaHoyGitHubActionsLandingRoleArn`, `PaHoyLandingBucketName`, `PaHoyLandingCloudFrontDistributionId` |

### 5.2 Local

| Component | Address | Notes |
| --- | --- | --- |
| API | `http://localhost:4000/v1` | `pnpm --filter @pahoy/api dev` |
| Gateway | `http://localhost:4001` (`/socket.io`) | `pnpm --filter @pahoy/gateway dev` |
| Frontend | `http://localhost:5173` | `npm run dev` |
| Postgres/PostGIS | host port **5433** (not 5432) | `pahoy-pg-dev`, user/pass/db `pahoy` |
| Redis | 6379 | `pahoy-redis-dev` (Socket.IO adapter) |
| MinIO | 9000 API / 9001 console | `pahoy-minio-dev`, bucket `pahoy` (private) |
| Compose nginx | `http://localhost:8080` | routes `/v1` and `/socket.io` |

```bash
# Infra
docker start pahoy-pg-dev pahoy-redis-dev pahoy-minio-dev

# Backend (root .env is git-ignored; must be exported — apps read process.env)
cd ../pahoy-backend
set -a; . ./.env; set +a
pnpm --filter @pahoy/api dev        # :4000
pnpm --filter @pahoy/gateway dev    # :4001
```

- Toolchain: Node **24**, pnpm **11.24.0** (corepack).
- Frontend `.env.local` (git-ignored): `VITE_API_URL=http://localhost:4000`,
  `VITE_SOCKET_URL=http://localhost:4001`.
- Android: JDK 21, `ANDROID_HOME=/home/magneto/Android/Sdk`.
- Backend `dev` processes are **session-scoped**; restart them in a new session.

---

## 6. Working conventions

1. One task at a time: implement → verify → review/approval → commit.
2. **Angular Conventional Commits** (`feat(scope): …`) with `-` bullet bodies.
3. Verify every task with the repo's build + focused tests
   (`pahoy-front`: `npm run build` + `npm run test`; backend: `pnpm -r typecheck` +
   `pnpm -r test`; infra: `npm run build` + `npm test`).
4. Never commit secrets; `.env*` stays local.
5. Spec-driven development for features: requirements → design → tasks, with
   approval gates. Existing example: `pahoy-front/.kilo/specs/pahoy-front-v1-migration/`.
6. Schema changes are applied with **`prisma db push`** while the platform is
   local-dev only; do **not** run `prisma migrate` (ADR 0007 amendment).

---

## 7. Sources of truth

1. `../pahoy-backend/docs/openapi.json` — exact shapes (runtime Zod → OpenAPI).
2. `../pahoy-backend/docs/frontend-integration.md` — narrative + migration mapping.
3. `../pahoy-backend/docs/adr/` — rationale, ADRs 0001–0011 (0007 amended).
4. `../pahoy-front/.kilo/specs/pahoy-front-v1-migration/HANDOFF.md` — frontend
   migration handoff, commit map, and verification evidence.
5. `../pahoy-infra/README.md` + `../pahoy-infra/docs/architecture-diagram.md` —
   infrastructure topology, outputs and secrets.

---

## 8. Suggested next actions

1. **Prepared, not executed (2026-12-22):** fill GitHub Actions secrets (§5.1) and run
   the first CD deploys — intentionally left as a checklist, local-only verification.
2. Decide OQ-F7 (surface contract cancel/update + delete-gig) and OQ-F8 (secure
   refresh-token storage).
3. Confirm `pahoy-landing` needs no content changes (branding review only).
4. Plan production hardening (managed secret rotation, multi-AZ, observability,
   autoscaling) when leaving the local-dev stage.
5. Resume `pahoy-e2e` only when it is needed again (create its remote then).

---

## Appendix — pending major dependency updates

Patch/minor updates were applied 2026-12-22 (see repo commits `chore(deps): …`).
Major-version updates below were **documented but intentionally not installed**
in that pass; verify with each repo's `outdated` before scheduling them.

Snapshot from `outdated` on 2026-12-22 (grouped; re-run `outdated` before scheduling):

- **pahoy-front:** `@capacitor/*` 8.x → 9.x (`@capacitor/assets` 3.x → 4.x),
  `react-router` 7.18 → 8.5, `motion` 12.x → 15.x, `vitest` 4.1 → 5.1,
  `typescript` 5.9 → 7.1, `vite-plugin-pwa` 1.3 → 2.0, `jsdom` 29 → 31,
  `globals` 16 → 17, `fast-check` 4.x → 5.x, `@testing-library/jest-dom` 7 → 8,
  `@trivago/prettier-plugin-sort-imports` 6.x → 7.x, `@types/node` 25 → 26.
- **pahoy-backend:** `eslint`/`@eslint/js` 9.39 → 10.x, `typescript` 5.9 → 7.1,
  `vitest` 3.2 → 5.1, `@types/node` 24 → 26.
- **pahoy-infra:** `@types/node` 24 → 26. (`typescript` stays pinned `~7.0.2`.)
- **pahoy-e2e / pahoy-backend-py:** not updated (paused / frozen legacy).
