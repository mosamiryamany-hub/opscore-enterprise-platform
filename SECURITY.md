# Security Posture

## Tenant Isolation (certified)
- Row-Level Security **ENABLED + FORCED** on tenant tables; policies keyed to a signed tenant context (`organization_id` boundary).
- Sessions bind to HMAC-signed tenant context; the production isolation gate reads **CERTIFIED** on the [public proof endpoint](https://opscore-platform.vercel.app/api/verify/release).

## Application Security
- HMAC-SHA256 token-fingerprinted sessions; login throttling; CSRF protection; strict Content-Security-Policy (`default-src 'self'`, no framing); hardened headers.
- Fail-closed production hold gates: traffic stays locked until release identity, isolation, and signature gates pass.
- OIDC-ready authentication architecture; email+password operating mode in production.

## Supply Chain
- Cosign **keyless signing** of release archives; SBOM in CycloneDX; SHA-256 provenance manifests for every release file.
- CodeQL static analysis on every change; **SonarCloud Quality Gate: PASSED (0 new issues, 0 hotspots)** — [evidence](https://sonarcloud.io/summary/new_code?id=mosamiryamany-hub_opscore-platform).

## Recovery
- Neon **PITR** (point-in-time recovery) covering full production data — gate PASS.
- Paired Backblaze B2 backup/readback/restore bundles — gate PASS; DR acceptance workflow included in source.

## Responsible Disclosure
Report vulnerabilities to the engineering contact in [BUYER-GUIDE.md](./BUYER-GUIDE.md). Do not open public issues for security reports.
