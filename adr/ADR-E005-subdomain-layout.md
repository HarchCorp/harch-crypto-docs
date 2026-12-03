# ADR-E005 — Subdomain layout

- **Status:** accepted (2026-12-03)

## Context

The ecosystem needs public URLs for: the corporate site (exists), the
product application, the research laboratory page, and the documentation
entry point. The founder delegated subdomain decisions to engineering.

## Decision

| Subdomain | Serves | Why a subdomain |
|---|---|---|
| `harchsecurity.tech` | corporate site (existing) | unchanged |
| `app.harchsecurity.tech` | `harch-cryptomap` | product lifecycle independent of the marketing site; its own deploy, its own failure domain; "app." is the convention buyers expect |
| `lab.harchsecurity.tech` | `harch-crypto-lab` static page | research identity distinct from product/commerce — supports the separation charter visibly |
| `docs.harchsecurity.tech` | `harch-crypto-docs` static page | neutral entry point for the ecosystem's governance |

Deliberately **not** created now:

- `api.harchsecurity.tech` — no backend service exists (ADR-E003); create
  it when there is a service to point it at.
- `status.harchsecurity.tech` — one product, no uptime SLA yet; premature.
- Any second-level domain (e.g. `harchcryptomap.com`) — fragments the
  brand; the product is a specialization of Harch Security, and the URL
  should say so.

## Consequences

- One zone (`harchsecurity.tech`), three new records — the exact records
  and Vercel steps are in [../operations/deployment.md](../operations/deployment.md).
- The corporate site links the subdomains; the subdomains link back — the
  relationship stays explicit for visitors and search engines.
