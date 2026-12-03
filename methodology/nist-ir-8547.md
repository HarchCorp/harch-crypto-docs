# NIST IR 8547 — the transition timeline, as published

*Reference sheet. Dates as published; nothing is projected onto other
jurisdictions. The same table drives the engine's knowledge base and the
product's methodology page.*

## The publications

| Publication | Date | What it is |
|---|---|---|
| FIPS 203 | 2024-08-13 | ML-KEM — module-lattice key-encapsulation (from CRYSTALS-Kyber) |
| FIPS 204 | 2024-08-13 | ML-DSA — module-lattice digital signatures (from CRYSTALS-Dilithium) |
| FIPS 205 | 2024-08-13 | SLH-DSA — stateless hash-based signatures (from SPHINCS+) |
| HQC selection announced | 2025-03-11 | a code-based KEM to complement ML-KEM — family diversity |
| Executive Order 14412 | 2026-06-22 | US federal mobilization on the quantum transition |
| OMB M-26-15 | 2026-06-24 | the implementing memo (inventory + migration requirements) |
| **NIST IR 8547 (final)** | **2026-10-27** | **Transition to Post-Quantum Cryptography Standards — the schedule** |

## The deadlines (US federal)

| Date | Requirement |
|---|---|
| 2030-01-02 | TLS 1.3 required (federal TLS profile) |
| 2030-12-31 | Key establishment off quantum-vulnerable algorithms — high-value assets / high-impact systems |
| 2031-12-31 | Digital signatures likewise |
| 2030 | SHA-1 disallowed in FIPS-validated modules |
| 2035 | All quantum-vulnerable public-key algorithms disallowed |

## Reading it correctly (what the branch encodes)

1. **Any key size.** The final report deprecates the algorithm *families*
   (RSA, ECC, finite-field DH) after 2030 regardless of key size. Key size
   still matters — but for classical strength, not for the deadline.
2. **Hybrid is permitted** during the transition (classical + ML-KEM key
   establishment), which is the practical pilot path.
3. **Federal scope, global effect.** The requirements bind US federal
   agencies; everyone else inherits them through the supply chain (vendors,
   clouds, standards bodies). The branch's public FAQ explains this chain
   without inventing local equivalents.

## How this maps into the ecosystem

- Engine knowledge base (`harch_crypto/risk.py`): `deprecated_2030` →
  deadline 2030; `disallowed_2030` (SHA-1) → 2030; `pqc_standard` → no
  deadline (destination).
- Risk weights: horizon ≥ 2030 adds the harvest-now-decrypt-later block
  (see [risk-engine.md](risk-engine.md)).
- Corporate site branch page: the same timeline, rendered for visitors,
  with each milestone traceable to the publication above.

## Sources

- csrc.nist.gov — FIPS 203/204/205 (August 2024), the HQC selection
  announcement (March 2025), and NIST IR 8547 final (2026-10-27).
- The federal actions: EO 14412 (2026-06-22), OMB M-26-15 (2026-06-24).
