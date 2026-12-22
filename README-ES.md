<p align="center">
  <img src="https://akton-pahoy.github.io/PaHoy/photos/BigLogo.png" alt="Pa'Hoy Logo" width="200"/>
</p>

<h1 align="center">Pa'Hoy — Talento Local, Pa' Hoy Mismo</h1>

<p align="center">
  <strong>Un marketplace geolocalizado que conecta el talento local con clientes que necesitan servicios y productos — reconstruyendo comunidades a través del intercambio económico.</strong>
</p>

<p align="center">
  <a href="https://pahoy.online">Landing</a> •
  <a href="https://app.pahoy.online">App en Vivo</a> •
  <a href="https://api.pahoy.online">API</a> •
  <a href="https://akton-pahoy.github.io/PaHoy/">Presentación</a> •
  <a href="./README.md">🇺🇸 English</a>
</p>

---

## Tabla de Contenidos

- [Repositorios](#repositorios)
- [Sobre el Proyecto](#sobre-el-proyecto)
- [El Problema que Resolvemos](#el-problema-que-resolvemos)
- [Qué Nos Diferencia](#qué-nos-diferencia)
- [Arquitectura](#arquitectura)
- [Stack Tecnológico](#stack-tecnológico)
- [Funcionalidades Principales](#funcionalidades-principales)
- [Resumen de la API](#resumen-de-la-api)
- [Infraestructura y Despliegue](#infraestructura-y-despliegue)
- [Estrategias de Desarrollo](#estrategias-de-desarrollo)
- [Seguridad y Compliance](#seguridad-y-compliance)
- [Diseño](#diseño)
- [Equipo](#equipo)
- [Roadmap Futuro](#roadmap-futuro)

---

## Repositorios

| Repositorio | Descripción | Enlace |
|------------|-------------|--------|
| **pahoy-backend** | API REST Django con descubrimiento geoespacial de talentos | [GitHub](https://github.com/AKTon-PaHoy/pahoy-backend) |
| **pahoy-front** | SPA mobile-first con React 19 | [GitHub](https://github.com/AKTon-PaHoy/pahoy-front) |
| **pahoy-infra** | Definiciones de infraestructura AWS CDK | [GitHub](https://github.com/AKTon-PaHoy/pahoy-infra) |

---

## Sobre el Proyecto

**Pa'Hoy** es una plataforma mobile-first diseñada para conectar el **talento local con clientes que necesitan servicios y productos** en su comunidad. Permitimos que emprendedores y trabajadores independientes — especialmente aquellos excluidos del mercado laboral tradicional — moneticen sus habilidades utilizando la **proximidad geográfica** como mecanismo principal de descubrimiento.

Nuestro objetivo es reconectar comunidades fragmentadas con el talento que existe dentro de ellas, fortaleciendo el tejido social a través del trabajo honesto y el intercambio económico local.

### Visión

Consolidarnos como la plataforma líder de servicios locales y herramientas para emprendedores, reconocida por fomentar la reconstrucción del tejido social y sanar comunidades a través de la reconexión, el trabajo honesto, el impulso al talento humano y el intercambio económico.

### Misión

Visibilizar el talento que existe dentro de las comunidades, conectarlo con quienes necesitan productos, servicios y soluciones personalizadas e inmediatas, impulsando el trabajo independiente y local, priorizando el apoyo a individuos y comunidades vulnerables.

---

## El Problema que Resolvemos

En muchas comunidades — particularmente en Latinoamérica — los trabajadores capacitados permanecen invisibles para potenciales clientes. El mercado informal (boca a boca, grupos de WhatsApp, búsquedas en redes sociales) domina, creando:

- **Alta fricción** al contratar prestadores de servicios desconocidos
- **Sin rendición de cuentas** ni sistemas de reseñas
- **Exclusión** de adultos mayores, personas con bajo conocimiento tecnológico y poblaciones vulnerables de la actividad económica
- **Comunidades fragmentadas** desconectadas del talento local

Pa'Hoy resuelve esto creando un **marketplace confiable basado en ubicación** donde cualquiera puede ofrecer sus habilidades y cualquiera puede encontrarlas cerca.

---

## Qué Nos Diferencia

| Característica | Pa'Hoy | Competidores Tradicionales |
|---------------|--------|---------------------------|
| **Marketplace dual** | Contrata Y ofrece servicios desde una sola cuenta | Generalmente unidireccional |
| **Descubrimiento por geolocalización** | Búsqueda por proximidad PostGIS (5km por defecto) | Listados a nivel ciudad |
| **UX inclusiva** | Diseñada para personas con bajo conocimiento tecnológico y adultos mayores | Interfaces complejas |
| **Validación social** | Reseñas y reputación impulsadas por la comunidad | Controladas por la plataforma |
| **Economía circular** | Los trabajadores también son clientes, creando flujo económico local | Modelo de servicio lineal |

---

## Arquitectura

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
              │   (Landing)      │ │   (SPA)          │ │ (API/WS, sin     │
              │                  │ │                  │ │  cache)          │
              └────────┬─────────┘ └────────┬─────────┘ └────────┬─────────┘
                       │ OAC                │ OAC                │ origen HTTP :80
                       ▼                    ▼                    ▼
              ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
              │  S3 (landing)    │ │  S3 (SPA React)  │ │  EC2 t3.micro    │
              │  HTML estático   │ │  build estático  │ │  Docker Compose: │
              └──────────────────┘ └──────────────────┘ │  nginx → api +   │
                                                          │  gateway + redis │
                                                          └────────┬─────────┘
                                                                   │ 5432 (SG→SG)
                                                                   ▼
                                                          ┌──────────────────┐
                                                          │  RDS PostgreSQL   │
                                                          │  + PostGIS        │
                                                          │  db.t4g.micro     │
                                                          │ (subnet aislada)  │
                                                          └──────────────────┘

   ECR (pahoy-api / pahoy-gateway)      SSM SecureStrings (/pahoy/dev/*)
   GitHub OIDC (CI/CD)                  Secrets Manager (credenciales DB)
   S3 media (privado, presignado)       Billing: CloudWatch + Budget + SNS
```

Las peticiones llegan a `api.pahoy.online` por HTTPS en CloudFront; la
distribución no cachea nada y reenvía REST (`/v1`) y el upgrade de Socket.IO
(`/socket.io`) a nginx en el host EC2. Los sitios estáticos son buckets S3
privados servidos por CloudFront con Origin Access Control.

---

## Stack Tecnológico

### Backend
| Tecnología | Propósito |
|-----------|-----------|
| Node.js 24 + TypeScript | Runtime |
| Express 4 + Zod | API REST (`/v1`) con validación en runtime |
| Prisma 7 (`@prisma/adapter-pg`) | Acceso a datos |
| PostgreSQL 18.3 + PostGIS | Base de datos + consultas geoespaciales |
| Redis | Caché y adaptador de Socket.IO |
| Socket.IO | Gateway en tiempo real (salas, mensajes, typing, presencia) |
| JWT + TOTP | Access/refresh tokens, 2FA opcional |
| S3 presigned PUT | Subida de medios (MinIO en dev) |
| Vitest + supertest | Tests |

### Frontend
| Tecnología | Propósito |
|-----------|-----------|
| React 19 + TypeScript 5.9 | Framework de UI |
| Vite 8 | Herramientas de build |
| Tailwind CSS 4 | Estilos |
| React Aria Components | Accesibilidad |
| Leaflet + React Leaflet | Mapas interactivos |
| Motion (Framer Motion) | Animaciones |
| Capacitor | Bundle APK Android |

### Infraestructura
| Tecnología | Propósito |
|-----------|-----------|
| AWS CDK (TypeScript) | Infraestructura como Código |
| CloudFront | CDN + HTTPS |
| S3 | Hosting estático + medios privados |
| EC2 + Docker Compose | Cómputo de API + gateway (t3.micro) |
| Amazon ECR | Registro de imágenes de contenedor |
| RDS | PostgreSQL + PostGIS administrado |
| SSM Parameter Store + Secrets Manager | Secretos de runtime |
| Route 53 | DNS |
| GitHub Actions + OIDC | CI/CD (sin credenciales estáticas) |
| CloudWatch + Budgets + SNS | Monitoreo de costos y alertas |

---

## Repositorios

| Repositorio | Descripción | Enlace |
|------------|-------------|--------|
| **pahoy-backend** | API Node.js 24 + TypeScript (`/v1`) + gateway Socket.IO | [GitHub](https://github.com/AKTon-PaHoy/pahoy-backend) |
| **pahoy-front** | SPA mobile-first con React 19 | [GitHub](https://github.com/AKTon-PaHoy/pahoy-front) |
| **pahoy-landing** | Landing page estática | [GitHub](https://github.com/AKTon-PaHoy/pahoy-landing) |
| **pahoy-infra** | Definiciones de infraestructura AWS CDK | [GitHub](https://github.com/AKTon-PaHoy/pahoy-infra) |
| **PaHoy** | Repo umbrella (docs cross-repo, presentación, assets) | [GitHub](https://github.com/AKTon-PaHoy/PaHoy) |

`pahoy-backend-py` es la implementación **legacy en Django**, conservada solo
como referencia de migración.

---

## Funcionalidades Principales

- **Registro y Autenticación** — JWT access + refresh rotativo, 2FA TOTP opcional
- **Perfiles Duales** — Cada usuario recibe automáticamente un perfil de Cliente y uno de Talento
- **Gestión de Habilidades** — Crear, actualizar y buscar habilidades por ubicación
- **Marketplace de Gigs** — Publicar y descubrir ofertas de servicios con búsqueda por distancia
- **Ciclo de Vida de Contratos** — Flujo Propuesta → Activo → Concluido con gestión de estados
- **Sistema de Reseñas** — Reseñas cruzadas entre clientes y talentos por contrato
- **Chat en Tiempo Real** — Salas Socket.IO vinculadas a gigs y contratos (mensajes, typing, presencia)
- **Mapas Interactivos** — Selección de ubicación y descubrimiento de servicios con Leaflet
- **Búsqueda Geolocalizada** — Consultas por proximidad con PostGIS (radio de 5km por defecto)
- **Multi-moneda** — Catálogo USD / VES / PEN, capturada por gig y contrato
- **Carga de Imágenes** — Subidas presignadas a S3, bucket privado con lecturas de corta vida
- **APK Android** — Experiencia nativa empaquetada con Capacitor

---

## Resumen de la API

El backend expone una API JSON versionada **`/v1`** (camelCase, sin slash final)
más un gateway Socket.IO en `/socket.io`:

| Grupo | Prefijo | Descripción |
|-------|---------|-------------|
| Autenticación | `/v1/auth/` | Registro, login, refresh rotativo, 2FA TOTP, cuenta + ubicación |
| Perfiles | `/v1/profile/` | Obtener y actualizar perfil |
| Habilidades | `/v1/skills/` | CRUD + búsqueda geoespacial |
| Gigs | `/v1/gigs/` | CRUD + búsqueda geoespacial |
| Contratos | `/v1/contracts/` | Ciclo de vida de propuestas (create/accept idempotentes) |
| Reseñas | `/v1/reviews/` | Sistema de reseñas cruzadas |
| Talentos | `/v1/talents/` | Búsqueda de talentos por ubicación |
| Chat | `/v1/chat/` | Creación de salas + mensajes con paginación por cursor |
| Monedas | `/v1/currencies/` | Catálogo público de monedas |
| Media | `/v1/media/` | Subida presignada + redirect 302 de lectura |
| Health | `/v1/health/` | Probes de liveness y readiness |

El contrato completo y generado vive en el repo backend:
[`docs/openapi.json`](https://github.com/AKTon-PaHoy/pahoy-backend/blob/main/docs/openapi.json)
(OpenAPI 3, generado desde los schemas Zod). El `api-spec.json` legacy (DRF,
`/api/`) es solo contexto de migración y no es autoritativo.

---

## Infraestructura y Despliegue

### Ambientes en Vivo

| Dominio | Servicio | Propósito |
|---------|----------|-----------|
| `pahoy.online` | CloudFront + S3 | Landing page |
| `app.pahoy.online` | CloudFront + S3 | SPA React |
| `api.pahoy.online` | CloudFront → EC2 (Docker Compose) | API Node `/v1` + gateway Socket.IO |

### Servicios AWS Utilizados

- **Amazon S3** — Hosting estático (landing + SPA) y medios privados
- **Amazon RDS** — PostgreSQL 18.3 con PostGIS (db.t4g.micro, 20GB gp3, subnet aislada)
- **Amazon EC2** — Host único t3.micro AL2023 con el backend via Docker Compose
- **Amazon ECR** — Imágenes `pahoy-api` / `pahoy-gateway`
- **AWS Systems Manager** — Secretos SecureString, acceso Session Manager, deploys por RunCommand
- **AWS Secrets Manager** — Gestión de credenciales de base de datos
- **Amazon CloudFront** — CDN, terminación HTTPS, pass-through de WebSocket
- **Amazon Route 53** — Gestión de DNS
- **AWS IAM + OIDC** — Despliegues de GitHub Actions sin credenciales
- **AWS WAFv2** — Web ACL en la distribución de la SPA
- **Amazon CloudWatch + Budgets + SNS** — Monitoreo de costos y alertas

### Pipeline CI/CD

Todos los repositorios se despliegan automáticamente al hacer push a `main`
mediante **GitHub Actions** usando **federación OIDC** (sin credenciales
estáticas de AWS):

- **Backend** → build + push de imágenes `pahoy-api` / `pahoy-gateway` a ECR,
  luego `docker compose pull && up -d` en el host vía SSM RunCommand
- **Frontend** → build + sync a S3 + invalidación de CloudFront
- **Landing** → sync a S3 + invalidación de CloudFront

Los cambios de schema se aplican con `prisma db push` (sin archivos de
migración mientras la plataforma sea solo local-dev — enmienda ADR 0007).

---

## Estrategias de Desarrollo

- Metodología de desarrollo **Agile**
- Desarrollo asistido por **IA Agéntica** con **Kiro** (IDE con IA)
- **Infraestructura como Código** via AWS CDK (TypeScript)
- **CI/CD** con GitHub Actions + OIDC (cero credenciales estáticas)
- **Angular Conventional Commits** para historial de git estandarizado
- **OpenAPI Specification 3** para documentación de la API
- **Spec-Driven Development** para features (requirements → design → tasks)
- **Topología de desarrollo orientada a free tier**, estructurada para escalar después
- **Aislamiento de entornos** y separación de responsabilidades

---

## Seguridad y Compliance

### Estrategia de Protección de Datos

Pa'Hoy aborda la protección de datos de forma proactiva, partiendo de la Ley 21.719 de Chile como base (la más estricta de Latinoamérica), lo que proporciona ~90% de cumplimiento automático con otras regulaciones regionales y casi-cumplimiento con GDPR.

**Principios clave:**
- Todos los datos loggeables se almacenan cifrados
- La ubicación se trata como dato personal en todos los territorios
- Un Oficial de Protección de Datos (DPO) designado entre los miembros fundadores
- Marco de compliance adaptable para expansión internacional

### Seguridad Técnica

- Access tokens JWT + refresh rotativo; 2FA TOTP opcional
- HTTPS en todas partes via CloudFront + certificados ACM
- Base de datos en subnet aislada (sin acceso público, SG→SG en 5432)
- Despliegues basados en OIDC (sin credenciales AWS almacenadas)
- Buckets S3 privados con Origin Access Control; media via URLs presignadas de corta vida
- Secretos de runtime en SSM SecureStrings / Secrets Manager (nunca en el repo)
- EC2 endurecido: sin SSH (SSM Session Manager), IMDSv2 obligatorio, ingress `:80`
  solo desde el prefix list administrado de CloudFront
- Protección WAFv2 Web ACL en la distribución de la SPA

---

## Diseño

Todas las decisiones de UI/UX siguen un sistema de diseño dedicado en Figma creado por nuestro equipo de diseño:

**[Ver Diseño en Figma](https://www.figma.com/design/21azV7Zha4GR2qbyTrCOBk/Pa--Hoy---App-Design)**

Herramientas de diseño: Figma, After Effects, Premiere, Illustrator, Claude Design

---

## Equipo

| Miembro | Rol |
|---------|-----|
| **Fares Akel** | Desarrollo Frontend y DevOps |
| **Rizcalla Akel** | Desarrollo Backend y Gestión de Base de Datos |
| **Guillermo Herrera** | Diseño, Producción e Identidad Visual |
| **Aidnes Sánchez** | QA / Estratega |
| **Juan Hernández** | InfraSec / Compliance Advisor |

**Nombre del equipo:** AKTon

---

## Roadmap Futuro

- Endurecimiento para producción (rotación administrada, multi-AZ, observabilidad, autoscaling)
- Sistema de procesamiento de pagos y facturación
- Flujo de verificación KYC (Conoce a tu Cliente)
- Blog y base de conocimiento
- Portal de atención al cliente
- Perfiles públicos
- Expansión a nuevos mercados geográficos

---

<p align="center">
  Construido con ☕ y <a href="https://kiro.dev">Kiro</a> para el Hackathon AWS + Kiro 2026
</p>
