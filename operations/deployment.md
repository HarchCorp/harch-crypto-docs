# Deployment — runbook and remaining authorizations

*What is live, what is code-ready, and the exact steps that require the
account owner. Nothing here needs engineering decisions — only credentials
that belong to the founder.*

## Current state

| Component | Repository | Status |
|---|---|---|
| `harchsecurity.tech` | `HarchCorp/harch-security` | **LIVE** — existing Vercel project, auto-deploy from `main` |
| Engine v0.1.0 | `HarchCorp/harch-crypto-engine` | pushed, CI green — a library/CLI, nothing to deploy |
| Product app v0.1.0 | `HarchCorp/harch-cryptomap` | pushed, CI green — **deployment pending** |
| Lab page | `HarchCorp/harch-crypto-lab` | pushed — **deployment pending** |
| Docs page | `HarchCorp/harch-crypto-docs` | pushed — **deployment pending** |

## Remaining authorizations (owner actions)

Three Vercel projects + three DNS records. Total time: ~15 minutes.

### 1. Product application — `app.harchsecurity.tech`

1. Vercel → **Add New… Project** → import `HarchCorp/harch-cryptomap`
   (framework auto-detected: Next.js; build `next build` — no env vars
   needed).
2. Assign the domain `app.harchsecurity.tech`.
3. DNS (wherever the `harchsecurity.tech` zone is managed): add the record
   Vercel displays, which will be one of:
   - `CNAME app → cname.vercel-dns.com`, or
   - `A app → 76.76.21.21` (if Vercel requests an A record).

### 2. Research laboratory — `lab.harchsecurity.tech`

1. Vercel → **Add New… Project** → import `HarchCorp/harch-crypto-lab`
   → set **Output Directory: `site`**, no build command.
2. Assign the domain `lab.harchsecurity.tech`.
3. DNS: `CNAME lab → cname.vercel-dns.com` (or the A record Vercel shows).

### 3. Documentation — `docs.harchsecurity.tech`

1. Vercel → **Add New… Project** → import `HarchCorp/harch-crypto-docs`
   → set **Output Directory: `site`**, no build command.
2. Assign the domain `docs.harchsecurity.tech`.
3. DNS: `CNAME docs → cname.vercel-dns.com` (or the A record Vercel shows).

### After the records

- Verify each subdomain serves 200 and shows the Vercel certificate.
- Tell engineering: the corporate site's branch page currently labels the
  subdomains "deployment pending" — one content commit flips them to live
  links.

## Notes

- **Costs:** the three new projects fit Vercel's Hobby tier for prototype
  traffic; moving to production traffic later is a Pro-plan decision, not
  an engineering one.
- **Secrets:** no environment variables are required by any of the three
  projects. The engine and the app are deliberately secret-free.
- **Rollback:** every project deploys from its repository's `main`; Vercel
  keeps instant rollbacks per project. The corporate site is untouched by
  any of the three deployments.
