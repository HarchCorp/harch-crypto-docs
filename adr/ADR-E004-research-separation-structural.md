# ADR-E004 — Research separation is structural

- **Status:** accepted (2026-12-03; codifies the Chantier 30 charter)

## Context

The branch's founding constraint: **strict separation between the
mathematical research laboratory and the commercial product.** Theoretical
findings must never be presented as operational attack capabilities without
scientific demonstration — and Harch does not attempt to break anything, so
no such demonstration exists to give.

Before the split, this separation was enforced editorially (page copy, FAQ,
disclaimers). Editorial rules decay under pressure; structural ones don't.

## Decision

Make the separation a property of the repository topology:

1. Research lives in `harch-crypto-lab` — notes, isolated experiments, its
   own charter (`charter/CHARTER.md`) with enforcement rules.
2. The lab repository **shares no code, no tooling and no data paths** with
   the engine or the product.
3. The lab publishes findings only as research notes; a finding that could
   affect the product's methodology travels as a **documentation change
   proposal here** (reviewed like any other change) — never as code, never
   as a claim.
4. The engine and the product may not cite lab research as capability; the
   corporate site links the lab as research, labeled non-operational.
5. Experiments are protocol-bound: self-generated data, no third-party
   systems, no capability-shaped output (see the lab's
   `EXPERIMENT_PROTOCOL.md`).

## Consequences

**Positive**
- Auditable: anyone can verify the boundary by inspecting the repositories.
- Robust: a future contributor cannot "just import" research code into the
  product; the path is documentation-first by construction.
- Honest by default: the structure makes overclaiming require a deliberate,
  visible act.

**Negative / costs**
- Some intellectual distance between research and engineering; mitigated
  by the docs repository as the (reviewed) meeting point.
- The lab's public page must be maintained separately — accepted, it is one
  static file.
