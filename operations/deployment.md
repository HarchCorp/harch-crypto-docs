# Deployment — runbook and remaining authorizations

*What is live, what is code-ready, and the exact steps that require the
account owner. Nothing here needs engineering decisions — only credentials
that belong to the founder.*

## Current state

| Component | Repository | Status |
|---|---|---|
| `harchsecurity.tech` | `HarchCorp/harch-security` | **LIVE** — existing Vercel project, auto-deploy from `main` |
| Engine v0.2.0 | `HarchCorp/harch-crypto-engine` | pushed, CI green — a library/CLI, nothing to deploy |
| Product app v0.2.0 | `HarchCorp/harch-cryptomap` | pushed, CI green, **verified buildable by Vercel's own builder (2026-12-06, `vercel build` exit 0, routes /, /demo, /methodology + /api/lab/[file])** — **Vercel project not yet created** |
| Lab page | `HarchCorp/harch-crypto-lab` | **LIVE at `harch-crypto-lab.vercel.app`** (2026-12-06, root 200 verified after repo-level `vercel.json` — `outputDirectory: site`; WALL 2: 32/32 browser checks; hero mobile padding fixed and re-verified live) — subdomain `lab.harchsecurity.tech` unassigned |
| Docs page | `HarchCorp/harch-crypto-docs` | **LIVE at `harch-crypto-docs.vercel.app`** (2026-12-06, root 200 verified, same repo-level `vercel.json` mechanism; honest status badges re-aligned) — subdomain `docs.harchsecurity.tech` unassigned |

## DNS status — verified in place (2026-12-03, re-verified 2026-12-04)

Engineering verified on 2026-12-03: the DNS records for
`app.`, `lab.` and `docs.harchsecurity.tech` **already exist** and point at
Vercel's anycast addresses (A records `216.198.79.65` / `64.29.17.65`
observed). TLS handshakes on the three subdomains are rejected **because no
Vercel project claims those domains yet** — not because DNS is missing.

Re-verified on 2026-12-04: all three subdomains still resolve to Vercel
anycast A records — Vercel answers in rotation among `216.198.79.1`,
`64.29.17.1`, `216.198.79.65` and `64.29.17.65` (the same anycast pools as
the live corporate site) — and HTTPS on all three still does not complete
the handshake, consistent with "no project claims the domain yet".

Consequence: **no DNS step remains.** The owner actions below are reduced to
creating the three Vercel projects and assigning the domains — about 10
minutes of clicking. The record specifications are kept at the end of each
step for reference and post-deployment verification.

## Remaining authorizations (owner actions)

Three Vercel projects, domain assignment only. Total time: ~10 minutes.

### 1. Product application — `app.harchsecurity.tech`

1. Vercel → **Add New… Project** → import `HarchCorp/harch-cryptomap`
   (framework auto-detected: Next.js; build `next build` — no env vars
   needed).
2. Assign the domain `app.harchsecurity.tech`.
3. DNS — already in place (verified 2026-12-03); for reference, the record
   Vercel would have asked for is one of:
   - `CNAME app → cname.vercel-dns.com`, or
   - `A app → 76.76.21.21` (if Vercel requests an A record).

### 2. Research laboratory — `lab.harchsecurity.tech`

1. Vercel → **Add New… Project** → import `HarchCorp/harch-crypto-lab`
   → set **Output Directory: `site`**, no build command.
2. Assign the domain `lab.harchsecurity.tech`.
3. DNS — already in place (verified 2026-12-03); for reference:
   `CNAME lab → cname.vercel-dns.com` (or the A record Vercel shows).

### 3. Documentation — `docs.harchsecurity.tech`

1. Vercel → **Add New… Project** → import `HarchCorp/harch-crypto-docs`
   → set **Output Directory: `site`**, no build command.
2. Assign the domain `docs.harchsecurity.tech`.
3. DNS — already in place (verified 2026-12-03); for reference:
   `CNAME docs → cname.vercel-dns.com` (or the A record Vercel shows).

### After the projects are created

- Verify each subdomain serves 200 and shows the Vercel certificate.
- Tell engineering: the corporate site's branch page currently labels the
  subdomains "deployment pending" — one content commit flips them to live
  links once the subdomains actually serve 200.

## Notes

- **Costs:** the three new projects fit Vercel's Hobby tier for prototype
  traffic; moving to production traffic later is a Pro-plan decision, not an
  engineering one.
- **Secrets:** no environment variables are required by any of the three
  projects. The engine and the app are deliberately secret-free.
- **Rollback:** every project deploys from its repository's `main`; Vercel
  keeps instant rollbacks per project. The corporate site is untouched by
  any of the three deployments.
