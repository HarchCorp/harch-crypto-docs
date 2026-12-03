# Harch Cryptographic Intelligence — Ecosystem Documentation

Architecture, decision records, methodology and runbooks for the Harch
Cryptographic Intelligence & Post-Quantum Readiness branch (HarchCorp).
This repository is the **neutral, cross-repo home** of the ecosystem's
governance: it documents what exists, why it is shaped that way, and what
remains to be authorized or configured.

> Public entry point: `docs.harchsecurity.tech` (static page in `site/`).
> The Markdown files in this repository are the source of truth.

## The ecosystem

```
                       harchsecurity.tech
                              │
              ┌───────────────┴────────────────┐
              │   harch-security (corporate)   │  communication only
              │   branch page + service offer  │
              └───────────────┬────────────────┘
                              │ links to, never ships
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
  harch-crypto-engine   harch-cryptomap    harch-crypto-lab
  discovery + risk      product app        research (separated)
  (Python, stdlib)      app.harch…         lab.harch…
        │                     │                     │
        └─────── data/lab ────┘             no code shared
                (generated dataset)         with either
                              │
                     harch-crypto-docs  ← you are here
                     docs.harchsecurity.tech
```

| Repository | Deploy | Role | Status |
|---|---|---|---|
| `HarchCorp/harch-security` | `harchsecurity.tech` | Corporate website + Post-Quantum Readiness Review offer | live (Vercel, auto-deploy from `main`) |
| `HarchCorp/harch-crypto-engine` | — (library/CLI) | Defensive discovery + risk + dependency graph + reporting engine, v0.2.0 | CI green (unit 38, selftest 31/31) |
| `HarchCorp/harch-cryptomap` | `app.harchsecurity.tech` (planned) | Product application: dashboard over the lab dataset | v0.2.0, CI green, deployment pending |
| `HarchCorp/harch-crypto-lab` | `lab.harchsecurity.tech` (planned) | Mathematical research laboratory | research notes published |
| `HarchCorp/harch-crypto-docs` | `docs.harchsecurity.tech` (planned) | This repository — governance | live as repository |

## Contents

- [architecture.md](architecture.md) — the ecosystem map, boundaries and data flows
- **Decisions** — [adr/](adr/): the ADR series for the ecosystem split and the dependency graph model
- **Methodology** — [methodology/risk-engine.md](methodology/risk-engine.md), [methodology/dependency-graph.md](methodology/dependency-graph.md), [methodology/nist-ir-8547.md](methodology/nist-ir-8547.md)
- **Operations** — [operations/deployment.md](operations/deployment.md) (runbook + remaining authorizations), [operations/runbook.md](operations/runbook.md)
- **Governance** — [governance/separation-charter.md](governance/separation-charter.md) — the research/commercial separation, cross-repo

## Principles (binding on all five repositories)

1. **Defensive only.** Nothing in the ecosystem attempts to break, stress
   or weaken a cryptographic mechanism. No attack tooling, ever.
2. **Honest status everywhere.** A laboratory prototype is labeled a
   laboratory prototype — on the site, in the product, in the docs.
3. **Research and commerce are structurally separated.** The lab repository
   shares no code with the product; the charter governs what either side may
   claim.
4. **Single source of truth.** The engine's algorithm knowledge and weights
   live in `harch-crypto-engine`; the application's port must pass the
   parity tests; methodology documents here cite the engine file and
   version they describe.
5. **Public sources.** Every date and claim about standards is traceable to
   a publication; conjectures are labeled as conjectures.

## Changelog

- **2026-12-03** — ecosystem split executed (Chantier 32): four repositories
  created, engine extracted to v0.1.0, product application v0.1.0 built,
  research laboratory opened, this documentation written.
- **2026-12-03** — dependency graph shipped (Chantier 33): engine v0.2.0
  (system-level graph, five evidence-derived edge types, deprecation
  chains, `graph.json` joining `report.json` as an engine output, CLI
  `harch-crypto graph`), application v0.2.0 ("Dependency graph" section in
  /demo). ADR-E006 and
  [methodology/dependency-graph.md](methodology/dependency-graph.md)
  added; deployment doc updated — DNS records verified in place, only the
  three Vercel projects remain.
- **2026-12-04** — accuracy pass: engine unit-test count corrected 36 → 38
  (a same-day DN-normalization fix, folded into v0.2.0, added 2 tests);
  runbook test counts refreshed (38 unit / 31-check selftest); the Harch
  Platform console bullet updated to its removal from the corporate site
  (Chantier 34); DNS status re-verified on 2026-12-04 (three subdomains
  still unclaimed, no TLS handshake).
