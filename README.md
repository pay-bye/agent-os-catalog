# Catalog

Catalog is the discovery surface for the public Agent OS component set. It points adopters to
component repositories, component-owned contracts, driver manifests, release pages, governance
docs, and security reporting surfaces.

Catalog does not decide compatibility, support status, release readiness, artifact integrity, or
installation commands. Those facts are owned by the component repositories and their published
release metadata.

## Component Pointers

- Runtime substrate:
  - Repository: `https://github.com/pay-bye/agent-os`
  - Component-owned facts: invocation contract, release schema, vocabulary schema, release
    artifacts, and attestations.
- Invocation framework:
  - Repository: `https://github.com/pay-bye/agent-os-invocation`
  - Component-owned facts: framework release metadata, conformance tests, and the published
    invocation contract it consumes.
- Codex app-server driver:
  - Repository: `https://github.com/pay-bye/agent-os-driver-codex-app-server`
  - Component-owned facts: driver manifest and driver release metadata.
- Manual driver:
  - Repository: `https://github.com/pay-bye/agent-os-driver-manual`
  - Component-owned facts: driver manifest and driver release metadata.

## Documents

- [Boundary](BOUNDARY.md)
- [Components](docs/components.md)
- [Adopter Guide](docs/adopter-guide.md)
- [Governance](GOVERNANCE.md)
- [Contributing](CONTRIBUTING.md)
- [Security](SECURITY.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)

## Boundary Rule

When catalog content conflicts with a component-owned contract, manifest, release page, or
governance file, the component-owned fact is authoritative. The catalog entry is corrected to point
to that fact.
