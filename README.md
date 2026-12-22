<p align="center">
  <img src="https://akton-pahoy.github.io/PaHoy/photos/BigLogo.png" alt="Pa'Hoy Logo" width="200"/>
</p>

<h1 align="center">Pa'Hoy — Local Talent, Right Now</h1>

<p align="center">
  <strong>A location-aware marketplace that connects local talent with clients who need services and products — rebuilding communities through economic exchange.</strong>
</p>

<p align="center">
  <a href="https://pahoy.online">Landing</a> •
  <a href="https://app.pahoy.online">Live App</a> •
  <a href="https://api.pahoy.online">API</a> •
  <a href="https://akton-pahoy.github.io/PaHoy/">Presentation</a> •
  <a href="./README-ES.md">🇪🇸 Español</a>
</p>

---

## Table of Contents

- [Repositories](#repositories)
- [About the Project](#about-the-project)
- [The Problem We Solve](#the-problem-we-solve)
- [What Makes Us Different](#what-makes-us-different)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Key Features](#key-features)
- [API Overview](#api-overview)
- [Infrastructure & Deployment](#infrastructure--deployment)
- [Development Strategies](#development-strategies)
- [Security & Compliance](#security--compliance)
- [Design](#design)
- [Team](#team)
- [Future Roadmap](#future-roadmap)

---

## Repositories

| Repository | Description | Link |
|-----------|-------------|------|
| **pahoy-backend** | Django REST API with geospatial talent discovery | [GitHub](https://github.com/AKTon-PaHoy/pahoy-backend) |
| **pahoy-front** | React 19 mobile-first SPA | [GitHub](https://github.com/AKTon-PaHoy/pahoy-front) |
| **pahoy-infra** | AWS CDK infrastructure definitions | [GitHub](https://github.com/AKTon-PaHoy/pahoy-infra) |

---

## About the Project

**Pa'Hoy** is a mobile-first platform designed to connect **local talent with clients who need services and products** delivered in their community. We enable entrepreneurs and independent workers — especially those excluded from the traditional labor market — to monetize their skills by leveraging **geographic proximity** as the core discovery mechanism.

Our goal is to reconnect fragmented communities with the talent that exists within them, strengthening the social fabric through honest work and local economic exchange.

### Vision

Become the leading platform for local services and entrepreneurship tools, recognized for rebuilding communities through reconnection, honest work, and direct economic impact on individuals.

### Mission

Make visible the talent within communities, connect it with those who need personalized and immediate solutions, drive independent local work, and prioritize support for vulnerable individuals and communities.

---

## The Problem We Solve

In many communities — particularly in Latin America — skilled workers remain invisible to potential clients. The informal market (word-of-mouth, WhatsApp groups, social media searches) dominates, creating:

- **High friction** when hiring unknown service providers
- **No accountability** or review systems
- **Exclusion** of elderly, low-tech-literacy, and vulnerable populations from economic activity
- **Fragmented communities** disconnected from local talent

Pa'Hoy solves this by creating a **trusted, location-first marketplace** where anyone can offer their skills and anyone can find them nearby.

---

## What Makes Us Different

| Feature | Pa'Hoy | Traditional Competitors |
|---------|--------|------------------------|
| **Dual marketplace** | Both hire AND offer services from one account | Usually one-sided |
| **Geographic-first discovery** | PostGIS proximity search (default 5km) | City-wide listings |
| **Inclusive UX** | Designed for low-tech-literacy and elderly users | Complex interfaces |
| **Social validation** | Community-driven reviews and reputation | Platform-controlled |
| **Circular economy** | Workers are also clients, creating local economic flow | Linear service model |

---

## Architecture

```
                    ┌───────────────────────────────────────────────┐
                    │            Route 53 — pahoy.online            │
                    └───┬──────────────────┬──────────────────┬─────┘
                        │                  │                  │
                 pahoy.online        app.pahoy.online    api.pahoy.online
                        │                  │                  │
                        ▼                  ▼                  ▼
              ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
              │   CloudFront     │ │   CloudFront     │ │   CloudFront     │
              │   (Landing)      │ │   (SPA)          │ │  (API/WS, no     │
              │                  │ │                  │ │   cache)         │
              └────────┬─────────┘ └────────┬─────────┘ └────────┬─────────┘
                       │ OAC                │ OAC                │ HTTP origin :80
                       ▼                    ▼                    ▼
              ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
              │  S3 (landing)    │ │  S3 (SPA React)  │ │  EC2 t3.micro    │
              │  static HTML     │ │  static build    │ │  Docker Compose: │
              └──────────────────┘ └──────────────────┘ │  nginx → api +   │
                                                          │  gateway + redis │
                                                          └────────┬─────────┘
                                                                   │ 5432 (SG→SG)
                                                                   ▼
                                                          ┌──────────────────┐
                                                          │  RDS PostgreSQL   │
                                                          │  + PostGIS        │
                                                          │  db.t4g.micro     │
                                                          │ (isolated subnet) │
                                                          └──────────────────┘

   ECR (pahoy-api / pahoy-gateway)      SSM SecureStrings (/pahoy/dev/*)
   GitHub OIDC (CI/CD)                  Secrets Manager (DB credentials)
   S3 media (private, presigned)        Billing: CloudWatch + Budget + SNS
```

Requests reach `api.pahoy.online` over HTTPS on CloudFront; the distribution
caches nothing and forwards REST (`/v1`) and the Socket.IO upgrade
(`/socket.io`) to nginx on the EC2 host. Static sites are private S3 buckets
served through CloudFront with Origin Access Control.

---

## Tech Stack

### Backend
| Technology | Purpose |
|-----------|---------|
| Node.js 24 + TypeScript | Runtime |
| Express 4 + Zod | REST API (`/v1`) with runtime validation |
| Prisma 7 (`@prisma/adapter-pg`) | Data access |
| PostgreSQL 18.3 + PostGIS | Database + geospatial queries |
| Redis | Cache and Socket.IO adapter |
| Socket.IO | Realtime gateway (rooms, messages, typing, presence) |
| JWT + TOTP | Access/refresh tokens, optional 2FA |
| S3 presigned PUT | Media uploads (MinIO in dev) |
| Vitest + supertest | Tests |

### Frontend
| Technology | Purpose |
|-----------|---------|
| React 19 + TypeScript 5.9 | UI framework |
| Vite 8 | Build tooling |
| Tailwind CSS 4 | Styling |
| React Aria Components | Accessibility |
| Leaflet + React Leaflet | Interactive maps |
| Motion (Framer Motion) | Animations |
| Capacitor | Android APK bundle |

### Infrastructure
| Technology | Purpose |
|-----------|---------|
| AWS CDK (TypeScript) | Infrastructure as Code |
| CloudFront | CDN + HTTPS |
| S3 | Static hosting + private media |
| EC2 + Docker Compose | API + gateway compute (t3.micro) |
| Amazon ECR | Container image registry |
| RDS | Managed PostgreSQL + PostGIS |
| SSM Parameter Store + Secrets Manager | Runtime secrets |
| Route 53 | DNS |
| GitHub Actions + OIDC | CI/CD (no static credentials) |
| CloudWatch + Budgets + SNS | Cost monitoring and alerting |

---

## Repositories

| Repository | Description | Link |
|-----------|-------------|------|
| **pahoy-backend** | Node.js 24 + TypeScript API (`/v1`) + Socket.IO gateway | [GitHub](https://github.com/AKTon-PaHoy/pahoy-backend) |
| **pahoy-front** | React 19 mobile-first SPA | [GitHub](https://github.com/AKTon-PaHoy/pahoy-front) |
| **pahoy-landing** | Static landing page | [GitHub](https://github.com/AKTon-PaHoy/pahoy-landing) |
| **pahoy-infra** | AWS CDK infrastructure definitions | [GitHub](https://github.com/AKTon-PaHoy/pahoy-infra) |
| **PaHoy** | Umbrella repo (cross-repo docs, presentation, assets) | [GitHub](https://github.com/AKTon-PaHoy/PaHoy) |

`pahoy-backend-py` is the **legacy Django** implementation, kept only for
migration reference.

---

## Key Features

- **User Registration & Authentication** — JWT access + rotating refresh, optional TOTP 2FA
- **Dual Profiles** — Every user gets both a Client and Talent profile automatically
- **Skills Management** — Create, update, and search skills by location
- **Gig Marketplace** — Post and discover service offerings with distance-based search
- **Contract Lifecycle** — Proposal → Active → Concluded workflow with status management
- **Review System** — Cross-reviews between clients and talents per contract
- **Real-time Chat** — Socket.IO rooms tied to gigs and contracts (messages, typing, presence)
- **Interactive Maps** — Leaflet-powered location selection and service discovery
- **Geolocation Search** — PostGIS-powered proximity queries (default 5km radius)
- **Multi-currency** — USD / VES / PEN catalog, captured per gig and contract
- **Image Upload** — Presigned S3 uploads, private bucket with short-lived reads
- **Android APK** — Capacitor-bundled native app experience

---

## API Overview

The backend exposes a versioned **`/v1`** JSON API (camelCase, no trailing
slashes) plus a Socket.IO gateway at `/socket.io`:

| Group | Prefix | Description |
|-------|--------|-------------|
| Authentication | `/v1/auth/` | Register, login, rotating refresh, TOTP 2FA, account + location |
| Profiles | `/v1/profile/` | Retrieve and update profile |
| Skills | `/v1/skills/` | CRUD + geospatial search |
| Gigs | `/v1/gigs/` | CRUD + geospatial search |
| Contracts | `/v1/contracts/` | Proposal lifecycle (idempotent create/accept) |
| Reviews | `/v1/reviews/` | Cross-review system |
| Talents | `/v1/talents/` | Location-based talent search |
| Chat | `/v1/chat/` | Room creation + cursor-paginated messages |
| Currencies | `/v1/currencies/` | Public currency catalog |
| Media | `/v1/media/` | Presigned upload + 302 read redirect |
| Health | `/v1/health/` | Liveness and readiness probes |

The full, generated contract lives in the backend repo:
[`docs/openapi.json`](https://github.com/AKTon-PaHoy/pahoy-backend/blob/main/docs/openapi.json)
(OpenAPI 3, generated from the runtime Zod schemas). The legacy
`api-spec.json` (DRF, `/api/`) is migration context only and is not authoritative.

---

## Infrastructure & Deployment

### Live Environments

| Domain | Service | Purpose |
|--------|---------|---------|
| `pahoy.online` | CloudFront + S3 | Landing page |
| `app.pahoy.online` | CloudFront + S3 | React SPA |
| `api.pahoy.online` | CloudFront → EC2 (Docker Compose) | Node API `/v1` + Socket.IO gateway |

### AWS Services Used

- **Amazon S3** — Static hosting (landing + SPA) and private media storage
- **Amazon RDS** — PostgreSQL 18.3 with PostGIS (db.t4g.micro, 20GB gp3, isolated subnet)
- **Amazon EC2** — Single t3.micro AL2023 host running the backend via Docker Compose
- **Amazon ECR** — `pahoy-api` / `pahoy-gateway` container images
- **AWS Systems Manager** — SecureString secrets, Session Manager access, RunCommand deploys
- **AWS Secrets Manager** — Database credential management
- **Amazon CloudFront** — CDN, HTTPS termination, WebSocket pass-through
- **Amazon Route 53** — DNS management
- **AWS IAM + OIDC** — Keyless GitHub Actions deployments
- **AWS WAFv2** — Web ACL on the SPA distribution
- **Amazon CloudWatch + Budgets + SNS** — Cost monitoring and alerting

### CI/CD Pipeline

All repositories deploy automatically on push to `main` via **GitHub Actions**
using **OIDC federation** (no static AWS credentials):

- **Backend** → build + push `pahoy-api` / `pahoy-gateway` images to ECR, then
  `docker compose pull && up -d` on the host through SSM RunCommand
- **Frontend** → build + S3 sync + CloudFront invalidation
- **Landing** → S3 sync + CloudFront invalidation

Schema changes are applied with `prisma db push` (no migration files while the
platform is local-dev only — ADR 0007 amendment).

---

## Development Strategies

- **Agile development** methodology
- **AI-assisted development** with **Kiro** (agentic AI IDE)
- **Infrastructure as Code** via AWS CDK (TypeScript)
- **CI/CD** with GitHub Actions + OIDC (zero static credentials)
- **Angular Conventional Commits** for standardized git history
- **OpenAPI 3 Specification** for API documentation
- **Spec-Driven Development** for features (requirements → design → tasks)
- **Free-tier-oriented development topology**, structured to scale later
- **Environment isolation** and separation of concerns

---

## Security & Compliance

### Data Protection Strategy

Pa'Hoy approaches data protection proactively, starting with Chile's Law 21.719 as the baseline (the strictest in Latin America), which provides ~90% automatic compliance with other regional regulations and near-GDPR compliance.

**Key principles:**
- All loggable data is stored encrypted
- Location is treated as personal data across all territories
- A designated Data Protection Officer (DPO) among founding members
- Adaptable compliance framework for international expansion

### Technical Security

- JWT access tokens + rotating refresh tokens; optional TOTP 2FA
- HTTPS everywhere via CloudFront + ACM certificates
- Database in an isolated subnet (no public access, SG-to-SG on 5432)
- OIDC-based deployments (no stored AWS credentials)
- Private S3 buckets with Origin Access Control; media via short-lived presigned URLs
- Runtime secrets in SSM SecureStrings / Secrets Manager (never in the repo)
- EC2 hardened: no SSH (SSM Session Manager), IMDSv2 required, ingress `:80` only
  from CloudFront's managed prefix list
- WAFv2 Web ACL protection on the SPA distribution

---

## Design

All UI/UX decisions follow a dedicated Figma design system created by our design team:

**[View Figma Design](https://www.figma.com/design/21azV7Zha4GR2qbyTrCOBk/Pa--Hoy---App-Design)**

Design tools used: Figma, After Effects, Premiere, Illustrator, Claude Design

---

## Team

| Member | Role |
|--------|------|
| **Fares Akel** | Frontend Development & DevOps |
| **Rizcalla Akel** | Backend Development & Database Management |
| **Guillermo Herrera** | Design, Production & Visual Identity |
| **Aidnes Sánchez** | QA / Estrategist |
| **Juan Hernández** | InfraSec / Compliance Advisor |

**Team name:** AKTon

---

## Future Roadmap

- Production hardening (managed rotation, multi-AZ, observability, autoscaling)
- Payment processing and billing system
- KYC (Know Your Customer) verification workflow
- Blog and knowledge base
- Customer service portal
- Public profiles
- Expanded geographic markets

---

<p align="center">
  Built with ☕ and <a href="https://kiro.dev">Kiro</a> for the AWS + Kiro Hackathon 2026
</p>
