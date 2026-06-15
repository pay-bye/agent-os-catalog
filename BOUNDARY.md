# Boundary

Catalog owns discovery and cross-reference material.

Catalog does not own:

- compatibility verdicts
- supported-version decisions
- release readiness
- release artifact integrity
- invocation contracts
- driver manifests
- install or update commands
- security advisories for component code

## Canonical Homes

| Fact | Canonical home |
|---|---|
| Runtime invocation contract | `github.com/pay-bye/agent-os`, `contracts/invocation/v1.openapi.yaml` |
| Runtime release schema | `github.com/pay-bye/agent-os`, `contracts/release/v1.schema.json` |
| Runtime vocabulary schema | `github.com/pay-bye/agent-os`, `contracts/vocabulary/v1.schema.json` |
| Invocation framework release metadata | `https://github.com/pay-bye/agent-os-invocation/releases` |
| Codex app-server driver manifest | Codex app-server driver repo, `internal/install/driver_manifest.json` |
| Codex app-server driver release metadata | `https://github.com/pay-bye/agent-os-driver-codex-app-server/releases` |
| Manual driver manifest | `github.com/pay-bye/agent-os-driver-manual`, `internal/install/driver_manifest.json` |
| Manual driver release metadata | `https://github.com/pay-bye/agent-os-driver-manual/releases` |

## Correction Rule

A catalog entry that starts deciding compatibility is wrong. Correct it by replacing the verdict
with a pointer to the component-owned contract, manifest, or release metadata.
