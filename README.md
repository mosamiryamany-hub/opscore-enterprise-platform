# OpsCore Enterprise Platform

[![Production Verified](https://img.shields.io/badge/Production-Verified-0E7A3B?style=for-the-badge&logo=vercel&logoColor=white)](https://opscore-platform.vercel.app/api/verify/release)
[![Live Health](https://img.shields.io/badge/API%20Health-Live-155EEF?style=for-the-badge&logo=statuspage&logoColor=white)](https://opscore-platform.vercel.app/api/health)
[![SonarCloud Quality Gate](https://img.shields.io/badge/SonarCloud-Passed-4E9BCD?style=for-the-badge&logo=sonarcloud&logoColor=white)](https://sonarcloud.io/summary/new_code?id=mosamiryamany-hub_opscore-platform)
[![Test Coverage](https://img.shields.io/badge/Coverage-84.18%25-success?style=for-the-badge)](https://sonarcloud.io/summary/new_code?id=mosamiryamany-hub_opscore-platform)
[![PostgreSQL 18](https://img.shields.io/badge/PostgreSQL-18%20%2B%20PostGIS%20%2B%20pgvector-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://opscore-platform.vercel.app/api/verify/database)
[![Node.js 22](https://img.shields.io/badge/Node.js-22.x-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![24h License](https://img.shields.io/badge/24h%20License-%24224%20USD-FF6B00?style=for-the-badge)](https://t.me/OpsCorePlatform)

Production-grade multi-tenant Field Operations, WMS & Commerce platform (Node.js 22, PostgreSQL 18 + PostGIS/pgvector, React Native) with cryptographic release attestation.

**Live production:** [https://opscore-platform.vercel.app/](https://opscore-platform.vercel.app/)

---

## 1. Executive Technical Overview

OpsCore Enterprise is a production-deployed, multi-tenant operational command and commerce platform engineered for high-reliability enterprise logistics, warehouse execution, field workforce orchestration, and omnichannel commerce.

Unlike loosely coupled SaaS templates, OpsCore is built around a deterministic, database-enforced architecture. Every operational state transition—from customer checkout to warehouse inventory ledger mutation and field work-order dispatch—is governed by strict tenant isolation, idempotent event processing, and cryptographically verifiable supply-chain provenance.

---

## 2. System Topology & Operational Architecture

```text
┌──────────────────────────────────────────────────────────────────────────┐
│                        Clients & Operator Surfaces                        │
│  Web / PWA (23 locales) · Contact Center (100 locales) · RN Android/iOS  │
└───────────────────────────────┬──────────────────────────────────────────┘
                                │ HTTPS / signed session cookies
┌───────────────────────────────▼──────────────────────────────────────────┐
│              OpsCore Runtime (Node.js 22 — modular monorepo)              │
│  REST / operational APIs · Control Plane · WMS · Dispatch · Commerce     │
│  Idempotent Inbox/Outbox · CSP / CSRF · HMAC token fingerprints          │
└───────────────────────────────┬──────────────────────────────────────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        │                       │                       │
        ▼                       ▼                       ▼
┌───────────────┐     ┌─────────────────┐     ┌──────────────────┐
│ PostgreSQL 18 │     │  Neon PITR      │     │ Backblaze B2     │
│ + PostGIS     │     │  full-data      │     │ encrypted paired │
│ + pgvector    │     │  recovery       │     │ backup bundles   │
│ RLS FORCED    │     └─────────────────┘     └──────────────────┘
│ 189+ tables   │
└───────────────┘

Supply chain: GitHub Actions → CodeQL → Cosign (Sigstore) → CycloneDX SBOM → SHA-256 provenance
```

---

## 3. Comprehensive Engineering Specifications

| Domain | Architectural Implementation & Engineering Standard |
| --- | --- |
| **Core Runtime** | Node.js 22.x unified server runtime serving both REST/operational APIs and web surfaces from a structured, modular monorepo. |
| **Database & Extensions** | PostgreSQL 18 configured with PostGIS (geospatial workforce tracking, polygon territories, and routing) and pgvector (AI semantic retrieval and knowledge indexing). |
| **Zero-Dependency Evaluation** | Embedded SQLite execution engine enabling instant local evaluation, CI smoke testing, and offline developer onboarding with zero external infrastructure. |
| **Multi-Tenant Isolation** | PostgreSQL Row-Level Security (RLS) ENABLED and FORCED across 189+ tenant tables (42+ granular RLS policies), enforced via cryptographically signed tenant-context session binding. Verified against cross-tenant leakage across 68 signed-session routes. |
| **Authentication & Edge Security** | Token-fingerprinted sessions (HMAC-SHA256), strict Content Security Policy (CSP), CSRF mitigation, hardened HTTP security headers, OIDC-ready authentication architecture, and fail-closed production hold gates. |
| **Event-Driven Reliability** | Idempotent Inbox/Outbox pattern supporting deterministic retries, message deduplication, Dead-Letter Queues (DLQ), and event replay—eliminating lost or duplicate order/dispatch executions. |
| **Immutable Inventory Ledger** | Append-only financial/inventory ledger enforced directly at the database layer via PostgreSQL triggers, serial/reservation integrity constraints, and 100+ versioned SQL migrations (000–100+). |
| **Disaster Recovery & PITR** | Full-data Neon Point-in-Time Recovery (PITR) validated via SHA-256 content-hash parity across 190 tables (0 mismatches), paired with encrypted Backblaze B2 paired-bundle backup/restore workflows. |
| **Observability & Assurance** | Pre-configured Grafana observability dashboards, real-time runtime evidence gates, chaos engineering suites, load-testing benchmarks, and 84.18% automated test coverage. |
| **Software Supply Chain** | Automated GitHub Actions CI/CD, CodeQL static security analysis, Sigstore Cosign keyless blob signing, CycloneDX SBOM generation, and SHA-256 provenance manifests bound to branch-protected `main`. |
| **Cross-Platform Clients** | **Web & PWA:** Responsive multi-surface interface localized in 23 languages.<br>**Contact Center:** Governed omnichannel workspace supporting 100 languages.<br>**Mobile:** Native Android & iOS applications built on React Native / Expo. |
| **Deployment Topologies** | Production-verified on Vercel, containerized Docker Self-Hosted (Docker Compose + PostgreSQL 18 + Caddy with automatic TLS), and direct bare-metal/VPS Node.js hosting. |

---

## 4. Eight Dedicated Operator Workspaces

1. **Authenticated Control Plane** — Safe-mode orchestration, anomaly ledger inspection, dynamic feature flags, and cryptographic recovery bundle export.
2. **Warehouse Operations (WMS)** — Strict role-separated internal console for receiving, putaway, cycle counts, procurement, and stock control.
3. **Order Fulfillment Desk** — High-throughput pick, pack, manifest, and ship execution isolated from public storefront traffic.
4. **GIS & Field Dispatch Control Room** — Real-time geospatial dispatcher map, technician telemetry, SLA tracking, and work-order routing.
5. **Digital Twin Engine** — Live operational state modeling, asset lifecycle signals, and verifiable database-resident event-chain integrity.
6. **Governed Contact Center** — Multilingual customer service workspace with confidence-scored AI handoffs and encrypted conversation transcripts.
7. **Commerce Storefront** — Customer-facing catalog, cart, checkout, payment orchestration, and real-time order tracking.
8. **Customer Service Portal** — Dedicated self-service workspace for work orders, field appointments, support cases, and documents.

---

## 5. Independent Live Verification & Cryptographic Proof

Every claim in this specification is backed by publicly accessible, machine-verifiable endpoints bound to the live production deployment (**v0.11.62**):

| Proof | Endpoint |
| --- | --- |
| **Live Production Deployment** | [https://opscore-platform.vercel.app/](https://opscore-platform.vercel.app/) |
| **Same-Origin Health Telemetry** | [https://opscore-platform.vercel.app/api/health](https://opscore-platform.vercel.app/api/health) |
| **Machine-Readable Release Proof (Schema v2)** | [https://opscore-platform.vercel.app/api/verify/release](https://opscore-platform.vercel.app/api/verify/release) |
| **Static Analysis & Code Quality Gate (SonarCloud)** | [SonarCloud — mosamiryamany-hub_opscore-platform](https://sonarcloud.io/summary/new_code?id=mosamiryamany-hub_opscore-platform) |

The release proof endpoint exposes real-time verification verdicts for production isolation certification, **68/68** signed tenant routes, Neon PITR SHA-256 parity, and Cosign CI signature verification.

### Transparent Disclosure of Buyer Residuals

In accordance with enterprise technical due diligence standards, the public `/api/verify/release` contract explicitly separates core certified platform capabilities from buyer-owned external integrations (`REMAINING_BUYER`):

1. **Mobile App Store Artifacts** — Buyer-specific Apple Developer / Google Play signing certificates, native binary builds, and store submission.
2. **Native Linguistic Review** — Native-speaker QA for the 99 machine-drafted Contact Center locale files (structural JSON integrity is verified).
3. **Licensed Geospatial Tiles/Routing** — Buyer-owned commercial map provider API keys (e.g., Mapbox/Google Maps) and routing quotas.
4. **Licensed Telephony / SIP** — Buyer-owned external call-center/telephony provider credentials and carrier trunks.

---

## 6. Commercial Acquisition & Source-Code Licensing

The complete, clean source-code repository—including Backend API, Web/PWA surfaces, 100+ PostgreSQL migrations, React Native Android/iOS source code, Docker Compose/Caddy configurations, and CI/CD provenance workflows—is held in a **Private GitHub Repository** and offered under a **Perpetual Commercial License**.

### License grant (what $224 includes)

- **Use** — deploy and operate the platform commercially
- **Modify** — change, extend, and rebrand the source
- **Resell** — redistribute and sell under your own brand (non-exclusive)

This is a **perpetual, non-exclusive commercial license** for the delivered source snapshot. It is **not** a transfer of intellectual-property ownership and **not** an exclusive grant.

### 24-hour price card — fixed window

| Item | Value |
| --- | --- |
| **Offer price** | **$224 USD** |
| **Rights** | Use · Modify · Resell (non-exclusive) |
| **Window** | **24 hours only** |
| **Window ends (UTC)** | **2026-12-31T07:00:00Z** |
| **Standard price after window** | **$6,000 USD** |

After `2026-12-31T07:00:00Z`, the offer reverts automatically to the standard **$6,000 USD** commercial license price.

---

## 7. Checkout & Technical Due Diligence

- **Official Instant Checkout (NOWPayments):** [https://nowpayments.io/](https://nowpayments.io/)
- **Direct Engineering & Acquisition Inquiries (Telegram):** [@OpsCorePlatform](https://t.me/OpsCorePlatform)

Upon confirmed payment verification, repository access and complete source-code delivery are coordinated immediately via Telegram.

---

OpsCore Enterprise Platform — public product surface.

Source code is licensed separately under the commercial terms above.
