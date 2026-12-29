# OpsCore Enterprise — System Architecture

## Topology

```text
┌────────────────────────────────────────────────────────────────────────┐
│                        Clients & Operator Surfaces                     │
│  Web / PWA (23 locales) · Contact Center (100 locales) · RN Android/iOS│
└───────────────────────────────┬────────────────────────────────────────┘
                                │ HTTPS / signed session cookies
┌───────────────────────────────▼────────────────────────────────────────┐
│             OpsCore Runtime (Node.js 22 — modular monorepo)            │
│  REST/operational APIs · Control Plane · WMS · Dispatch · Commerce     │
│  Idempotent Inbox/Outbox (retry · dedup · DLQ · replay)                │
│  CSP / CSRF · HMAC token fingerprints · signed tenant context          │
└───────────────────────────────┬────────────────────────────────────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        ▼                       ▼                       ▼
┌─────────────────┐   ┌──────────────────┐   ┌─────────────────────────┐
│ PostgreSQL 18   │   │ Object/Backup    │   │ Observability           │
│ PostGIS pgvector│   │ Neon PITR + B2   │   │ Grafana · runtime gates │
│ Forced RLS      │   │ paired bundles   │   │ chaos/load acceptance   │
│ append-only     │   │ DR acceptance    │   │ predictive intelligence │
│ ledger          │   └──────────────────┘   └─────────────────────────┘
└─────────────────┘
```

## Core Principles

1. **Database-enforced tenancy.** Every tenant table carries `organization_id` with Row-Level Security **ENABLED and FORCED**; sessions bind to a signed tenant context; production isolation is continuously certified (`productionIsolationCertification = CERTIFIED` on the public proof endpoint).
2. **No lost or double-executed orders.** Cross-service events flow through idempotent Inbox/Outbox consumers with retry, deduplication, dead-letter queues, and replay — verified by dedicated acceptance suites.
3. **Append-only financial truth.** The inventory ledger is protected by database triggers; mutations are reservations/serials-scoped and audit-chained.
4. **Signed, reproducible releases.** Every production release binds source commit → CI pipeline → deployment via `github-actions-cli-assertion`, with Cosign-signed archives and SBOM (CycloneDX) provenance.

## Module Map

| Domain | Contents |
|---|---|
| `backend/src` | API server, dispatch, WMS, commerce, portal, contact center, world model, predictive intelligence |
| `backend/sql/postgres` | Numbered migration chain (000→100+): schema, RLS, policies, ledger, indexes |
| `backend/web` | Operator workspaces (control plane, dispatcher map, store, portals, simulation rooms) |
| `mobile` | React Native / Expo sources for Android and iOS |
| `deploy/`, `infra/`, `ops/` | Docker, Compose, Caddy, operational scripts |
| `observability/` | Dashboards, runtime evidence, chaos and load suites |

## Data Flow (order journey)

Store checkout → `commerce.order.submitted.v1` event → idempotent Inbox consumer → WMS reservation/ledger mutation (append-only) → fulfilment & dispatch (GIS) → shipment events → customer portal notifications — every hop tenant-scoped, every write idempotent.
