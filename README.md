# OpsCore Enterprise Platform

[![Production Verified](https://img.shields.io/badge/Production-Verified-0E7A3B?style=for-the-badge&logo=vercel&logoColor=white)](https://opscore-platform.vercel.app/api/verify/release)
[![Live Health](https://img.shields.io/badge/API%20Health-Live-155EEF?style=for-the-badge&logo=statuspage&logoColor=white)](https://opscore-platform.vercel.app/api/health)
[![SonarCloud Quality Gate](https://img.shields.io/badge/SonarCloud-Quality%20Gate%20Passed-4E9BCD?style=for-the-badge&logo=sonarcloud&logoColor=white)](https://sonarcloud.io/summary/new_code?id=mosamiryamany-hub_opscore-platform)
[![Security](https://img.shields.io/badge/Security-Hardened-8A2BE2?style=for-the-badge&logo=shield&logoColor=white)](./SECURITY.md)
[![PostgreSQL 18](https://img.shields.io/badge/PostgreSQL-18%20%2B%20PostGIS%20%2B%20pgvector-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://opscore-platform.vercel.app/api/verify/database)
[![Node.js 22](https://img.shields.io/badge/Node.js-22.x-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)

**Production-deployed, multi-tenant Field Operations, WMS & Commerce platform** — engineered for enterprise logistics, warehouse execution, field workforce orchestration, dispatch/GIS, and omnichannel commerce. Delivered as **full source code under a commercial operating license** (operate, modify, redistribute, rebrand).

**Live production:** [https://opscore-platform.vercel.app/](https://opscore-platform.vercel.app/) · **Machine-readable release proof:** [api/verify/release](https://opscore-platform.vercel.app/api/verify/release)

---

## 1. Executive Overview

OpsCore runs the complete operational journey **Store → WMS → Fulfilment → Dispatch → Delivery → Customer Portal** on one deterministic, database-enforced core. Every state transition is governed by forced Row-Level Security, idempotent event processing (Inbox/Outbox with retry, dedup, DLQ, replay), an append-only inventory ledger, and cryptographically signed release provenance.

This is not a template. It is the system that is running in production today — and the proof is public and machine-readable, not a PDF.

## 2. Independently Verifiable Evidence (all links live-checked)

| Claim | Evidence | Link |
|---|---|---|
| Platform live | HTTP 200 (verified 2026-12-29) | [opscore-platform.vercel.app](https://opscore-platform.vercel.app/) |
| Health endpoint | HTTP 200 (verified 2026-12-29) | [/api/health](https://opscore-platform.vercel.app/api/health) |
| Release status **PASS**; source commit & deployment identity bound | `sourceCommitIdentitySource: github-actions-cli-assertion`; deployment `production` | [/api/verify/release](https://opscore-platform.vercel.app/api/verify/release) |
| Production tenant isolation | gate `productionIsolationCertification = CERTIFIED` | [/api/verify/release](https://opscore-platform.vercel.app/api/verify/release) |
| Release archive signature & attestation | `PASS` / `PASS_CI_VERIFIED` (Cosign) | [/api/verify/release](https://opscore-platform.vercel.app/api/verify/release) |
| Point-in-time recovery (Neon PITR, full production data scope) | `PASS_PRODUCTION_FULL_DATA_PITR_SCOPE` | [/api/verify/release](https://opscore-platform.vercel.app/api/verify/release) |
| Recovery bundle (paired B2/DR scope) | `PASS_PRODUCTION_FULL_DATA_RECOVERY_SCOPE` | [/api/verify/release](https://opscore-platform.vercel.app/api/verify/release) |
| Signed tenant-session route coverage | `PASS_PRODUCTION_ROUTE_SCOPE` (68/68 signed production routes) | [/api/verify/release](https://opscore-platform.vercel.app/api/verify/release) |
| SonarCloud Quality Gate | **PASSED — 0 new issues, 0 security hotspots** (verified 2026-12-28) | [SonarCloud new code](https://sonarcloud.io/summary/new_code?id=mosamiryamany-hub_opscore-platform) |
| Security rating & measures | live measures page | [SonarCloud measures](https://sonarcloud.io/component_measures?id=mosamiryamany-hub_opscore-platform&metric=security_rating&view=list) |

Buyer-residual items (by design, owned by the buyer after acquisition): commercial map & telephony licensing, store publishing accounts, code-signing keys, human translation review — tracked as `REMAINING_BUYER` gates on the same public proof endpoint.

## 3. Eight Operator Workspaces

| # | Workspace | Purpose |
|---|---|---|
| 1 | **Control Plane** | Organization, access and tenant administration |
| 2 | **Dispatcher Map (GIS)** | Live field mapping, routing overlays, geo-fenced operations |
| 3 | **WMS & Fulfilment** | Warehouses, bins, stock, ledger, reservations, serials |
| 4 | **Commerce Storefront** | Orders, marketplace, payments, fulfillment pipeline |
| 5 | **Customer Portal** | Order tracking, notifications, self-service |
| 6 | **Contact Center** | 100-locale multilingual customer operations |
| 7 | **Decision Simulation & Workflow Command** | Rollback-safe scenario simulation and transition previews |
| 8 | **World Model / Observability** | Operational digital twin, anomaly & predictive intelligence surfaces |

## 4. Technology Stack & Requirements

- **Runtime:** Node.js 22.x (single codebase: API + web)
- **Database:** PostgreSQL 18 + PostGIS (geospatial) + pgvector (vector search); SQLite engine included for zero-dependency local evaluation
- **Clients:** Web/PWA (23 locales), Contact Center (100 locales), React Native (Android + iOS full source)
- **Hosting options:** Vercel (running in production today), Docker self-hosted (Compose + PostgreSQL + Caddy), direct Node.js — see [DEPLOYMENT.md](./DEPLOYMENT.md)

## 5. Security, Isolation & Recovery

- Forced **Row-Level Security** across the tenant schema with signed tenant-context session binding — production gate **CERTIFIED**
- Append-only inventory ledger enforced by database triggers; HMAC-SHA256 token-fingerprinted sessions; strict CSP; CSRF protection
- Full-data **PITR** on Neon plus paired **Backblaze B2** backup/restore — both production-scope gates **PASS**
- Detailed posture: [SECURITY.md](./SECURITY.md)

## 6. Acquisition — Limited Launch Offer

Full commercial license: **operate, modify, and redistribute** (including rebranding), with complete source delivery. This is a license grant, not a rental.

| Launch window (24 hours) | Price | Standard |
|---|---|---|
| First 6 hours | **$1,500** | ~~$6,000~~ |
| Second 6 hours | **$3,000** | ~~$6,000~~ |
| Final 12 hours | **$4,500** | ~~$6,000~~ |
| After the window | $6,000 | $6,000 |

**Secure checkout (direct payment link):** [https://nowpayments.io/payment/?iid=6429949985](https://nowpayments.io/payment/?iid=6429949985)

**Direct contact — Telegram:** [**@OpsCorePlatform**](https://t.me/OpsCorePlatform) — licensing questions, delivery walkthrough, or pre-purchase verification.


Delivery after payment confirmation: private source-repository access + complete delivery package + handover session. Exact deliverables, external dependencies, and the step-by-step process: [BUYER-GUIDE.md](./BUYER-GUIDE.md). License terms: [LICENSE-TERMS.md](./LICENSE-TERMS.md).

## 7. Documentation

[Architecture](./ARCHITECTURE.md) · [Deployment](./DEPLOYMENT.md) · [Security](./SECURITY.md) · [Buyer Guide](./BUYER-GUIDE.md) · [Changelog](./CHANGELOG.md) · [License Terms](./LICENSE-TERMS.md)

---

**Contact:** [@OpsCorePlatform](https://t.me/OpsCorePlatform) · **Checkout:** [https://nowpayments.io/payment/?iid=6429949985](https://nowpayments.io/payment/?iid=6429949985)

*All evidence links on this page were HTTP-verified and the gate values read from the live proof endpoint on 2026-12-29.*
