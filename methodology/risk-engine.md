# Methodology — the risk engine

*Source of truth: `harch_crypto/risk.py` in
[HarchCorp/harch-crypto-engine](https://github.com/HarchCorp/harch-crypto-engine)
(v0.2.0). The product application's TypeScript port is parity-tested
against it (ADR-E003).*

## Purpose

Turn a CryptoMap inventory into an **ordered, justified migration queue**.
The engine classifies published properties of algorithms; it never measures
or attempts to break anything (see the
[separation charter](../governance/separation-charter.md)).

## Determinism

The score is a pure function of `(asset, context)`:

- fixed weights (below), no randomness, no clock dependence in the score,
- two passes over the same inventory produce the same queue — asserted in
  the engine's lab selftest (31/31) and unit suite, and enforced against
  the application's TypeScript port by the parity tests.

## Knowledge base (published properties only)

Every inventoried algorithm maps to a family with three properties:
quantum-vulnerability (Shor-relevant), accepted minimum key strength, and
NIST status.

| NIST status | Families | Deadline (year) |
|---|---|---|
| `pqc_standard` | ML-KEM, ML-DSA, SLH-DSA (FIPS 203/204/205) | none — migration targets |
| `ok` | HMAC-SHA-256, SHA-2, AES | 2035 (revisit horizon) |
| `deprecated_2030` | RSA, EC (incl. ECDSA, Ed25519), DH — **any key size** | 2030 |
| `disallowed_2030` | SHA-1 (in FIPS-validated modules) | 2030 |
| `broken` | 3DES | now |

The `deprecated_2030` row is the IR 8547 final report's hardening: the
deprecation applies to the algorithm families at any key size (see
[nist-ir-8547.md](nist-ir-8547.md)).

## Scoring — fixed weights

| Signal | Weight | Rationale |
|---|---|---|
| Quantum-vulnerable public-key mechanism | **+40** | Shor-relevant (RSA/EC/DH/Ed25519); deprecated after 2030, disallowed after 2035 |
| Already-broken classical mechanism | **+40** | e.g. 3DES — replace now, quantum is not the binding constraint |
| SHA-1 in the signature path | **+30** | disallowed after 2030 in validated modules |
| Key below accepted minimum | **+25** | e.g. RSA < 2048, EC < 256 |
| Data sensitivity | **+6 × tier** (1–5) | what the mechanism protects |
| Harvest-now-decrypt-later (horizon ≥ 2030) | **+15** | data recorded today can be decrypted once the mechanism falls |
| Horizon ≥ 2035 | **+5** | outlives the disallowance date |
| Horizon beyond the mechanism's deadline | **+5** | confidentiality outlives the algorithm's allowed lifetime |
| Replacement complexity | **+4 × tier** (1–3) | longer work starts earlier |
| Already post-quantum | **0** | destination, no pressure |

Worked example — the lab's legacy payment host (RSA-1024 certificate,
SHA-256 signature, sensitivity 5, horizon 2036, complexity 3):
`40 (quantum) + 25 (1024 < 2048) + 30 (sens 5×6) + 15 (HNDL) + 5 (≥2035) + 5 (2036 > 2030) + 12 (complexity 3×4) = 132`
— which is exactly the score the dashboard shows at rank 1.

## The asset register (client-validated context)

The engine consumes context the client validates:

| Field | Meaning | Range |
|---|---|---|
| `protects` | what the mechanism protects (human description) | free text |
| `sensitivity` | data sensitivity tier | 1–5 |
| `horizon` | year the protected data may become public | year |
| `complexity` | replacement complexity (embedded HSMs, vendor locks) | 1–3 |

This register is why priorities are defensible in front of a board: every
score decomposes into published properties (the knowledge base) and
client-validated context (the register), each written down.

## Change control

- A weight or knowledge-base change is a **pull request in the engine
  repository** citing the publication that motivates it.
- The change bumps the engine version and regenerates the demo dataset;
  the application's parity tests fail until its port matches — by design.
- This document is updated in the same change.

## Chantier 30 success criteria — status

| # | Criterion | State |
|---|---|---|
| 1 | Functioning inventory engine on lab infrastructure | done in lab (engine v0.2.0, selftest 31/31) |
| 2 | Cryptographic dependency map | done — system-level dependency graph, engine v0.2.0 ([dependency-graph.md](dependency-graph.md)) |
| 3 | Documented, reproducible risk engine | done (this document + fixed weights + tests) |
| 4 | NIST-aligned methodology | done (IR 8547, FIPS 203/204/205 mapping) |
| 5 | Prototype tested on lab infrastructure | done (CI: unit + selftest on Python 3.9–3.12) |
| 6 | Exportable report | done (Markdown + JSON + CBOM, from the engine and the app) |
| 7 | Clearly-scoped commercial offer | done — bounded pilot on the corporate site |
