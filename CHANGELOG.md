# Changelog

## v0.11.63 — 2026-12-29 (Commercial Readiness)
- Public commercial presentation repository published: architecture, deployment, security, buyer guide, license terms.
- Evidence links re-verified live (HTTP 200): platform, health, release-proof, SonarCloud Quality Gate (PASSED — 0 new issues).
- Production release identity re-confirmed: source commit `a2388478516f…`, deployment `dpl_63rCJL3i83HNQEM41WyodRbjGXq7` (production), identity source `github-actions-cli-assertion`, CI pipeline PASS.

## v0.11.62 — 2026-12-28 (Engineering Closure)
- SonarCloud fail-closed CI integration; New-Code baseline against 0.11.62; Quality Gate PASSED.
- PR #1308 merged after required checks (verify, vercel-contract-verify, isolated-postgres acceptance) all green.
- Android Commercial Release and iOS Native Archive Validation both SUCCESS on final SHA.
- Production gates: isolation CERTIFIED, PITR PASS (full data scope), B2/DR recovery bundle PASS, release signature PASS (Cosign), signed tenant route coverage PASS.

## v0.11.61 and earlier
- Full engineering ledger maintained in the private source repository (delivery includes the complete history).
