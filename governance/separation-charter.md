# The separation charter — cross-repository edition

*The same four rules published on
[harchsecurity.tech/en/crypto-intelligence](https://harchsecurity.tech/en/crypto-intelligence),
restated as the binding governance text of the ecosystem. Each repository
carries its own copy adapted to its role; this is the canonical version.*

## The rules

1. **No attack claims.** No theoretical result is ever presented as an
   operational capability. The ecosystem does not claim, imply or market
   the ability to break, stress or weaken RSA, ECC or any other
   cryptographic mechanism.
2. **Isolated experiments.** Laboratory experiments run on data we
   generated, against systems we built. Nothing touches third-party
   infrastructure. Commercial engagements run under written authorization,
   on a scope defined with the client.
3. **Public sources, labeled unknowns.** Every date, figure and claim is
   traceable to a public publication. Conjectures are labeled as
   conjectures; extrapolations show their assumptions.
4. **Structural separation.** Research (`harch-crypto-lab`) shares no
   code, tooling or data path with the product (`harch-crypto-engine`,
   `harch-cryptomap`). Findings travel between them only as reviewed
   documentation changes (ADR-E004).

## How each repository applies them

| Repository | Application |
|---|---|
| `harch-security` | The branch page publishes the charter and the FAQ "Is this about breaking RSA?" (answer: no); the service page scopes what a Readiness Review includes and excludes. |
| `harch-crypto-engine` | README charter; defensive-only code; discovery collectors record what is deployed, they never interact beyond reading. |
| `harch-cryptomap` | Honest status badges; the dashboard renders laboratory data only; the methodology page documents the defensive scope. |
| `harch-crypto-lab` | Full laboratory charter with enforcement; protocol-governed experiments; the questions we do not chase, stated publicly. |
| `harch-crypto-docs` | This document; ADR-E004; change control that keeps methodology and marketing bounded to what exists. |

## Enforcement and precedence

- Repository maintainers reject violating contributions.
- The stricter reading wins any doubt.
- If a rule here ever conflicts with commercial convenience, the rule
  wins — that is the point of writing it down.
