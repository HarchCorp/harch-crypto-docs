# ADR-E006 — The dependency graph model: evidence-derived edges, never inferred ones

- **Status:** accepted (2026-12-03, Chantier 33)
- **Context:** [../architecture.md](../architecture.md),
  [../methodology/dependency-graph.md](../methodology/dependency-graph.md)

## Context

Chantier 30's success criterion 2 — a dependency map: which systems rely on
which cryptographic mechanisms — was **partial** in engine v0.1.0. What
existed was flat: the CBOM export (an algorithm list per asset) and the
client-validated asset register (free-text `protects` values). Nothing
connected a business system to the algorithm its security depends on, so the
inventory could rank assets but could not answer the question a migration
board actually asks: if this algorithm is deprecated, which business flows
are exposed?

## Decision

Engine v0.2.0 ships a system-level dependency graph
(`harch_crypto/dependency.py`) with **three node kinds** — system, asset,
algorithm — and **exactly five edge types**, every edge derived from
evidence the engine already holds:

- **`protects`** — from the client-validated asset register;
- **`key_match`** and **`serves`** — by SPKI SHA-256 fingerprint match;
- **`issued_by`** — by issuer-DN == subject-DN match, with the CA present in
  the inventory — **a CA node is never invented**;
- **`uses_algorithm`** — from the inventory.

On top of the graph, **deprecation-impact chains**: one chain per (system,
quantum-vulnerable algorithm) reachable pair — the best path from the system
to the algorithm, carrying the 2030 deprecation deadline for
quantum-vulnerable public-key families per NIST IR 8547. A chain's score and
reasons are taken **verbatim from the risk engine** (the terminal asset's
score) — the graph module never rescores.

Determinism carries over from the risk engine: everything is sorted, and two
runs over the same inventory produce byte-identical output except
`generated_at`.

## Consequences

**Positive**
- `graph.json` joins `report.json` as an engine output; the product
  application consumes it read-only via the frozen contract
  `harch-crypto-dependency-graph/1.0` — no second implementation, no drift.
- Every edge is auditable back to evidence (a register value, a fingerprint
  match, a DN match, an inventory classification) — the same defensibility
  the risk engine has.
- Criterion 2 is now testable end to end: 36 unit tests (22 carried over,
  14 new), lab selftest 31/31, zero risk-score drift on pre-existing
  assets — the graph adds structure without touching the scores.

**Negative / costs**
- The graph only knows what the register and inventory say: a system with no
  `protects` value in the register has no system node. Honest silence
  instead of inference.
- Exactly five edge types is a commitment: a sixth requires a new evidence
  rule, this ADR's amendment, and a contract version bump if the JSON shape
  changes.

**Alternatives considered**
- Inferred edges (name heuristics between hosts and assets): rejected — no
  evidence; not defensible in front of a board.
- CBOM as the graph carrier: rejected — the CBOM format is a flat list of
  algorithms per asset. It stays what it is (an export format); a graph
  needs nodes and typed edges.

## Compliance

- Chantier 30 success criterion 2 — "a dependency map: which systems rely
  on which cryptographic mechanisms" — done at system level, tested
  (engine v0.2.0).
- Separation charter: the graph classifies published properties and
  client-validated context; it measures nothing, attacks nothing.
