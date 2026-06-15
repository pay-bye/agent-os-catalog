# Governance

Catalog maintainers own discovery, cross-reference structure, and contributor rules for this
repository.

## Decision Ownership

- Component repositories own their contracts, manifests, releases, security advisories, and install
  instructions.
- Catalog maintainers own links and navigation across those component-owned facts.
- A catalog pull request cannot change component compatibility. It can only point to the component
  fact that carries that decision.

## Release Authority

Catalog releases publish discovery material only. A catalog release does not release, certify, or
support any component.

## Changes

Governance changes that alter component ownership require the affected component repository to carry
the same ownership change in its own governance or contract material.
