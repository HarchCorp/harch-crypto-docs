# Methodology — the dependency graph

*Source of truth: `harch_crypto/dependency.py` in
[HarchCorp/harch-crypto-engine](https://github.com/HarchCorp/harch-crypto-engine)
(v0.2.3), JSON contract `harch-crypto-dependency-graph/1.0`. It layers on
top of the risk engine documented in [risk-engine.md](risk-engine.md) —
which stays the only scorer. The additive v0.2.3 extension (published
public keys, SSH SPKI evidence) is recorded in
[ADR-E007](../adr/ADR-E007-public-keys-ssh-spki.md).*

## Purpose

Answer the question the flat inventory cannot: **if a quantum-vulnerable
algorithm is deprecated, which business systems are exposed?** The graph
links business systems → cryptographic assets → algorithms, using only
evidence the engine already holds — the client-validated asset register and
the inventory. It never infers a relationship.

## The node model

| Node kind | What it is | Where it comes from |
|---|---|---|
| `sys:` system | a business system | the distinct `protects` values of the client-validated asset register |
| asset | an inventoried item (certificate, key, …) | the inventory, at its scanned location (e.g. `lab://certs/legacy_payment_rsa1024.pem`) |
| `algo:` algorithm | family + key size | as classified by the risk engine's knowledge base (e.g. `algo:rsa-1024`) |

## The edge types — and their evidence

| Edge | Direction | Evidence rule |
|---|---|---|
| `protects` | system → asset | the register's `protects` value for that asset |
| `key_match` | asset → asset | identical SPKI SHA-256 fingerprint (certificate → private key; since v0.2.3 also certificate → public key and public key → private key — the certificate publishes that key material, the public half belongs to that private key) |
| `serves` | asset → asset | SPKI SHA-256 fingerprint match — the endpoint (TLS since v0.2.0, SSH host key since v0.2.3 via the wire format) presented key material present in an inventory certificate |
| `issued_by` | asset → CA asset | issuer-DN == subject-DN match, with the CA present in the inventory — a CA node is never invented |
| `uses_algorithm` | asset → algorithm | the inventory's classification |

No other edge type exists (ADR-E006): an edge without one of these five
evidences is not drawn.

## Deprecation-impact chains

- One chain per **(system, quantum-vulnerable algorithm) reachable pair** —
  the best path from the system node to the algorithm node.
- The chain carries the deprecation deadline: **2030** for
  quantum-vulnerable public-key families (RSA, EC, DH — any key size), per
  [NIST IR 8547](nist-ir-8547.md).
- The chain's business meaning: the system's exposure to the deprecation of
  an algorithm it reaches through the graph — the impact of quantum
  deprecation traced back to the business flow.
- **Score = the terminal asset's risk-engine score**, taken verbatim with
  its reasons — the graph module never rescores. The graph adds structure;
  the risk engine stays the only scorer.

## Worked examples (the committed demo dataset)

The demo dataset, regenerated from engine v0.2.3, contains **39 nodes and 43
edges** — `protects` 13, `uses_algorithm` 19, `key_match` 8, `issued_by` 2,
`serves` 1 — and **10 chains**.

1. **Direct dependence — the top chain.**
   `sys:legacy-cardholder-data-flows` —`protects`→
   `lab://certs/legacy_payment_rsa1024.pem` —`uses_algorithm`→
   `algo:rsa-1024`, score **132** — the terminal asset's risk-engine score
   (the worked example decomposed in [risk-engine.md](risk-engine.md)).

2. **Traversing a certificate authority.**
   `sys:customer-portal-sessions` —`protects`→ the portal certificate
   —`issued_by`→ the lab root CA —`uses_algorithm`→ `algo:rsa-3072`, score
   **107** — the path crosses the PKI: the system depends not only on what
   its certificate uses, but on what the issuing CA uses.

3. **A published public key joins the map (v0.2.3).**
   The portal key's OpenSSH-format public half
   (`lab://pubkeys/portal_rsa2048.pub`) is collected as a `public-key` asset
   and linked by its SPKI fingerprint: certificate →`key_match`→ public key
   →`key_match`→ private key. The deploy Ed25519 public half is classified
   (`ssh-ed25519`, quantum-vulnerable) even though it matches no certificate
   — published keys no longer score 0 by being invisible.

## Determinism

Same guarantee as the risk engine: nodes, edges and chains are sorted, and
two runs over the same inventory produce byte-identical output — except the
`generated_at` timestamp (ADR-E006). The engine's v0.2.3 release passed its
full unit suite (104 tests — every supported SSH key type cross-checked
byte-for-byte against openssl's own SPKI conversion) and lab selftest
(34/34), with zero risk-score drift on pre-existing assets.

## Where the graph surfaces

- CLI: `harch-crypto graph`;
- report JSON: additive `graph` + `chains` keys (existing consumers
  unaffected);
- report Markdown: a "Dependency chains" section;
- the product application: consumes `graph.json` **read-only** via the
  frozen contract `harch-crypto-dependency-graph/1.0` — its "Dependency
  graph" section (KPI band, layered diagram, expandable chains, JSON
  export) renders exactly what the engine produced.

## Change control

Same rules as [risk-engine.md](risk-engine.md): an edge rule or node-model
change is a **pull request in the engine repository** citing its motivation;
it bumps the engine version and regenerates the demo dataset; the
application's tests fail until its rendering matches — by design; this
document is updated in the same change. The JSON contract is frozen at
`harch-crypto-dependency-graph/1.0` — the v0.2.3 extension added node kinds
and evidence rules **additively** (ADR-E007) without a shape change; a JSON
shape change requires a contract version bump, never a silent edit.
