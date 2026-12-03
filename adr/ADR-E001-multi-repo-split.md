# ADR-E001 — Split the Cryptographic Intelligence branch into dedicated repositories

- **Status:** accepted (2026-12-03, Chantier 32)
- **Context:** [architecture.md](../architecture.md)

## Context

The branch (launched in Chantier 30) lived entirely inside
`HarchCorp/harch-security`, together with the corporate website that
auto-deploys to production from `main`. Three lifecycles were coupled:
communication, product engineering, and research. The research/commercial
separation was an editorial rule, not a structural property.

## Decision

Split into five repositories with explicit boundaries:

| Repository | Role |
|---|---|
| `harch-security` | corporate site (unchanged deploy) |
| `harch-crypto-engine` | the Python engine — extracted, packaged, versioned |
| `harch-cryptomap` | the product application |
| `harch-crypto-lab` | the research laboratory |
| `harch-crypto-docs` | cross-repo governance and documentation |

## Consequences

**Positive**
- The production website can no longer be risked by product or research
  changes; each repository deploys (or not) on its own.
- The engine gets semantic versioning and CI independent of web releases —
  its release cadence follows NIST publications.
- The research separation becomes physical: the lab shares no code,
  tooling or data path with the product.
- Ownership and access control can differ per repository later.

**Negative / costs**
- Five repositories to keep coherent; mitigated by this docs repository,
  cross-referenced ADRs, and the parity tests that pin engine/app behavior
  together.
- One more data hand-off (engine → demo dataset → app) — governed by the
  provenance note and regeneration script.

**Alternatives considered**
- Keep everything in `harch-security` (rejected: the coupling above).
- A monorepo for engine + app + lab (rejected: defeats the structural
  separation the charter requires; the corporate site still needed its own
  deploy isolation).

## Compliance

- Chantier 30 constraint: "strict separation between the mathematical
  research laboratory and the commercial product" — satisfied structurally.
- Founder authority (2026-12-03): full architectural freedom, including new
  repositories and subdomains, with the mandate to minimize unnecessary
  repositories — five repos, each with a distinct lifecycle, none
  speculative.
