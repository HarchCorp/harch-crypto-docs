# ADR-E007 — Additive graph-contract extension: published public keys and SSH SPKI evidence

- **Status:** accepted (2026-12-06, Chantier 53)
- **Context:** [../architecture.md](../architecture.md),
  [../methodology/dependency-graph.md](../methodology/dependency-graph.md),
  [ADR-E006](ADR-E006-dependency-graph.md)

## Context

ADR-E006 froze the dependency-graph contract
(`harch-crypto-dependency-graph/1.0`) at three node kinds and five edge
types. Two inventory blind spots survived inside that shape, both listed as
open roadmap-rank-10 items:

1. **Published public keys were invisible.** Every real estate carries
   public-key files outside certificates: OpenSSH `.pub` lines (deploy
   keys, host keys, `authorized_keys` exports) and PEM SubjectPublicKeyInfo
   exports. None were collected — a quantum-vulnerable public key deployed
   in the estate scored 0 as "no evidence", a false negative of exactly the
   kind the engine exists to prevent.
2. **SSH endpoints could never originate a `serves` edge.** The
   `dependency.py` docstring claimed TLS/SSH, but the SSH collector recorded
   only the key-type name — no SPKI fingerprint — so the fingerprint match
   the `serves` edge requires could never happen (doc/impl mismatch, engine
   finding 5).

## Decision

Engine v0.2.3 extends the contract **additively** — the schema string stays
`harch-crypto-dependency-graph/1.0`, no existing node, edge, evidence or
score changes meaning:

- **New asset kind `public-key`** — public keys on disk, collected from PEM
  SubjectPublicKeyInfo files (openssl `-pubin`; properties read from the DER
  by the new stdlib `harch_crypto/spki.py`) and OpenSSH one-line `.pub`
  files (parsed from the RFC 4251/4253/5656/8709 wire format).
- **`key_match` evidence extended** to the same SPKI fingerprint rule across
  the new kind: certificate → public key (the certificate publishes that key
  material) and public key → private key (the public half belongs to that
  private key). Direction convention unchanged: edges point toward the more
  sensitive object.
- **`serves` reaches SSH** — `ssh-keyscan` keys are parsed from the wire
  format and now carry their exact size and SPKI SHA-256 fingerprint; an SSH
  endpoint whose host key matches an inventory certificate links to it on
  the same `spki-sha256:<12>` evidence as TLS. Unknown key types
  (`sk-*`, `*-cert-*`) are still inventoried by name without a fingerprint —
  absence of evidence, never a guess.
- **`classify` gains a case-insensitive KB fallback** (`_KB_LOWER`): the
  algorithm names `id-ecPublicKey`/`rsaEncryption` previously resolved only
  in exact case, and a bare public key has no signature field to rescue it —
  an EC public key scored 0 "unknown" while its own certificate scored 56.
  No KB entry changed; zero drift on pre-existing assets.

The cryptomap parser accepts both new kinds (they were silently dropped
before — the same data-loss class the alias mechanism fixed in v0.2.0), and
the TS port mirrors the seven KB entries it was missing
(`md5`, `dsa`, `ssh-dss`, `x25519`, `x448`, `ed448`,
`md5withrsaencryption`) plus the case-insensitive fallback.

## Evidence standard (unchanged)

The SSH wire → SPKI DER conversion is cross-checked in the engine's test
suite against openssl's own DER conversion of the same key material:
every supported type must produce a byte-identical SPKI SHA-256 fingerprint
(two independent implementations agreeing). Malformed, truncated or
inconsistent input yields `None` — the parser can only refuse, never
invent.

## Consequences

**Positive**
- The CBOM covers published public keys: deploy keys and host keys are now
  classified and scored, closing roadmap rank 10.
- `serves` works from both transport surfaces the docstring always claimed.
- Demo dataset demonstrates the full chain (certificate → public key →
  private key) on real SPKI evidence: assets 16→19, chains 9→10.
- No contract version bump: consumers built against `…/1.0` keep working
  (the cryptomap "no data loss" smoke test enforces it).

**Negative / costs**
- `key_match` can now form triangles (cert → pub → priv next to the direct
  cert → priv edge). All three edges carry the same evidence; the redundancy
  is the price of completeness, and the layout already renders grouped
  edges.
- The SSH collector's fingerprint coverage is limited to the four RFC
  families it fully understands; foreign key types stay fingerprint-less.

## Compliance

- Roadmap rank 10 — "engine inventory extensions" — fully closed
  (SPKI collection + SSH `serves` edges).
- Separation charter: the wire parser reads published public material only;
  it measures nothing, attacks nothing.
- Verification: engine 104 unit tests (87→104) + selftest 34/34 (31→34);
  cryptomap 44 vitest (41→44), tsc/eslint/build/390px-viewport clean;
  dataset refreshed from the released tag v0.2.3 (zero drift,
  `check_sync` exit 0 by CI on both sides).
