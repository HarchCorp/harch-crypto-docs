# CRYPTO_DOCS_STATE

## Status

Audited and factually accurate as of 2026-12-04; all internal links resolve; CI (structure + link check) green locally; pending: the three Vercel project creations (owner action). **2026-12-05: sentinel scope declared explicitly in architecture.md (roadmap rank 11 closed).**
**2026-12-06: the Vercel projects exist (founder imported the three repos) but the docs/lab projects served 404 at `/` (repo root served as static root). Fixed at repo level: `vercel.json` added at the repository root — `outputDirectory: site` encodes in code the runbook's « Output Directory: site, no build command », plus ecosystem-standard security headers. Production domain `docs.harchsecurity.tech` still unassigned (DNS ready, project must claim it — owner dashboard action).**
**2026-12-06 (chantier 53): ADR-E007 recorded — the dependency-graph contract extends additively (new `public-key` kind; key_match reaches published public keys; SSH host keys carry SPKI fingerprints and can originate `serves` edges; schema stays 1.0). methodology/dependency-graph.md aligned with engine v0.2.3 (39 nodes / 43 edges / 10 chains, public-key worked example); architecture.md data-flow updated. The ADR series is now ADR-E001–E007.**

## What the project is

The governance and documentation repository of the Harch Cryptographic
Intelligence & Post-Quantum Readiness branch (HarchCorp): the ecosystem
architecture map, the ADR series (ADR-E001–E007), the methodology documents
(risk engine, dependency graph, NIST IR 8547), the separation charter, and
operations runbooks/deployment notes. It is the source of truth for the
five-repo ecosystem (`harch-security`, `harch-crypto-engine`,
`harch-cryptomap`, `harch-crypto-lab`, `harch-crypto-docs`), whose factual
accuracy about the other four repos is its core quality bar. Destined for
`docs.harchsecurity.tech` (static page in `site/`, Vercel project creation
pending).

## Content map

| Path | Content |
|---|---|
| `README.md` | Ecosystem overview, repo table, principles, changelog |
| `architecture.md` | Split rationale, boundaries, data flow, deployment topology |
| `adr/ADR-E001..E006` | Multi-repo split; stdlib-only engine; demo dataset + TS parity port; structural research separation; subdomain layout; dependency-graph model |
| `methodology/risk-engine.md` | Fixed weights, knowledge base, worked example (132), Chantier 30 criteria |
| `methodology/dependency-graph.md` | Node model, five edge types, deprecation chains, worked examples (132/107) |
| `methodology/nist-ir-8547.md` | Publication and deadline reference sheet |
| `governance/separation-charter.md` | Cross-repo research/commerce separation rules |
| `operations/deployment.md` | Live/pending state, DNS status, the three remaining Vercel owner actions |
| `operations/runbook.md` | Dataset regeneration, test suites, release procedure, site update cycle |
| `site/index.html` | Static entry page for docs.harchsecurity.tech |
| `.github/workflows/ci.yml` | CI: required files present + internal markdown links resolve |

## What works

- CI checks (run locally 2026-12-04): all required files present;
  14 Markdown files, 23 internal links — all resolve
  (`scripts/agent5_linkcheck.py` at the workspace root).
- Every load-bearing cross-repo claim verified against the other
  repositories and the live infrastructure (2026-12-04) — see Verification.
- Engine, application and lab suites re-executed from clean copies: engine
  38/38 unit tests + 31/31 selftest checks; corporate site
  `test_build.sh` (296 pages, EN/FR parity) and `e2e_chantier30.py`
  (51/51 checks) both pass in a scratch copy.

## What is broken or inaccurate

**Fixed this session (2026-12-04):**

1. Engine unit-test count stated as 36 (README table, methodology/
   dependency-graph.md) and 22 (runbook) — stale; the same-day DN-
   normalization fix (engine `41c80de`, folded into v0.2.0) brought the
   suite to 38. Corrected to 38 with dated phrasing; runbook selftest
   count corrected 18 → 31 checks.
2. architecture.md claimed the Harch Platform console "is untouched by
   this split; its own lifecycle continues in its repository" — the console
   was removed from `harch-security` entirely (Chantier 34, commit
   `b0d0299`, 2026-12-03 18:22 UTC). Bullet rewritten to state the removal.
3. operations/deployment.md DNS section cited only one anycast IP pair as
   "observed" — Vercel answers in rotation among four addresses; added a
   dated 2026-12-04 re-verification (records exist, TLS still unclaimed).

**Outstanding (not in this repo's power to fix):**

- `docs.harchsecurity.tech`, `app.`, `lab.` still serve no TLS: the three
  Vercel projects do not exist yet (owner action, ~10 min, see
  operations/deployment.md).

## Work completed this session

| SHA | Message |
|---|---|
| `89ff7bb` | `docs(honnêteté) : badges d'état de la page alignés sur la réalité vérifiée — lab et docs passés à « live · *.vercel.app » (domaine explicité pending), app reste deploy pending` — 2026-12-06 |
| (this push) | `fix(hero mobile) : padding horizontal rétabli sur .hero (le shorthand écrasait celui de .wrap) — mesuré en production : h1 à x=0 sur 375px` — détecté par passe VLM WALL 3, confirmé DOM, corrigé |
| `9a96179` | `deploy(racine) : vercel.json — outputDirectory « site » codé en dur dans le dépôt ; corrige le 404 racine du projet Vercel (l'artefact se servait à /site/index.html) ; en-têtes de sécurité alignés sur l'écosystème (nosniff, Referrer-Policy, X-Frame-Options)` — 2026-12-06, avec mise à jour de ce fichier d'état |

### Previous session (2026-12-05)

| SHA | Message |
|---|---|
| `717d5ee` | `docs(portée) : sentinel déclaré explicitement hors branche cryptographique` — architecture.md « What deliberately did NOT change » gagne la déclaration explicite que `harch-sentinel` (observatoire CTI, GitHub Pages) est une division séparée sans contrat/dataset/code partagés avec la branche crypto (rank 11 du roadmap : « currently implicit » → fermé) ; vérification liens locale OK |

### Previous sessions (2026-12-04)

| SHA | Message |
|---|---|
| `2c00856` | docs(exactitude) : compteurs de tests alignés sur le moteur — 36→38 tests unitaires (correctif norm_dn plié dans la v0.2.0, exécutés localement : 38 OK), runbook actualisé (38 unitaires, selftest 31 vérifiés) |
| `66fe3ae` | docs(architecture) : console « Harch Platform » retirée du site corporate le 2026-12-03 (chantier 34) — le libellé « cycle de vie inchangé » était obsolète ; statut du document daté 2026-12-04 |
| `13be7e9` | docs(déploiement) : DNS app/lab/docs revérifié le 2026-12-04 — rotation anycast Vercel (4 IP observées), TLS toujours sans projet Vercel ; README : statut moteur à 38 tests + entrée changelog de la passe d'exactitude |

Plus this state file (`CRYPTO_DOCS_STATE.md`).

## Verification

Link check (2026-12-04, `agent5_linkcheck.py` + CI's own checker): 14
Markdown files, 23 internal links, 0 broken — includes anchors.

Fact-check against the other repositories (local clones at their pushed
`origin/main` states; live checks over the network, 2026-12-04):

- Engine v0.2.0, stdlib-only, Python ≥3.9, zero third-party deps
  (`pyproject.toml`, `discovery.py: ENGINE_VERSION = "0.2.0"`) — as
  documented. CLI `harch-crypto graph` exists; `report.json` gains additive
  `graph`/`chains` keys (selftest asserts it; observed PASS).
- Demo data path: ran `lab/export_demo.py` in a scratch copy —
  34 nodes / 33 edges (protects 10, uses_algorithm 16, key_match 4,
  issued_by 2, serves 1) / 9 chains; nodes and chains byte-identical to
  `harch-cryptomap@HEAD data/lab/graph.json` (only SPKI fingerprint
  strings differ, as fixtures regenerate per run). Top chains: 132
  (legacy-cardholder-data-flows → rsa-1024), 107 (customer-portal-sessions
  → portal cert — issued_by → lab root CA → rsa-3072) — exactly as
  documented in methodology/dependency-graph.md.
- Risk weights (risk-engine.md table) match `harch_crypto/risk.py`
  constants exactly (40/40/30/25/6×sens/15/5/5/4×complexity/0); worked
  example decomposes to 132.
- NIST mapping in nist-ir-8547.md matches `risk.py` `NIST_DATES`
  (deprecated_2030→2030, disallowed_2030→2030, pqc_standard→None,
  ok→2035, broken→2026).
- Application: `package.json` v0.2.0, Next.js ^16.1.1, `src/lib/risk.ts`,
  18 test cases in `src/tests/` (parity + graph), CI runs bun
  lint/typecheck/test/build — as documented.
- Corporate site: live (302 → `/en/`), built by `site/src/harch/build_v4.py`,
  `test_build.sh` → 296 pages, `e2e_chantier30.py` → 51/51 (both re-run in a
  scratch copy); `/en/crypto-intelligence` (charter + FAQ) and
  `services/pqc-readiness` (Included/Excluded) exist — as documented.
- Lab: `charter/CHARTER.md`, `experiments/EXPERIMENT_PROTOCOL.md`, both
  experiment scripts, five research notes, `site/index.html` — as
  documented.
- DNS/Live (2026-12-04): `harchsecurity.tech` serves; `app.`, `lab.`,
  `docs.` resolve to Vercel anycast but complete no TLS handshake (no
  project claims them) — "deployment pending" statuses remain truthful.

## Blockers & access limitations

- GitHub API rate-limited from this sandbox without `gh` (not installed);
  issues/PRs for HarchCorp/harch-crypto-docs observed as **none** (empty
  list via authenticated API call). GitHub Actions run results ("CI
  green") could not be observed directly; the underlying suites were
  re-run locally instead (all pass).
- External NIST sources (csrc.nist.gov) were not re-fetched; IR 8547
  dates are consistent with the engine's knowledge base, which is the
  documented encoding source.
- Other repositories are read-only for this agent; discrepancies found in
  them are reported, not fixed (see final report).
- Concurrent audits: sibling repos may receive new commits during/after
  this audit; observations are timestamped 2026-12-04.

## Exact next steps (ranked)

1. Owner: create the three Vercel projects and assign domains
   (operations/deployment.md §1–3; ~10 min, no DNS work left).
2. After the subdomains serve 200: the `site/index.html` badges here were
   already re-aligned on 2026-12-06 to the verified intermediate state
   (live on Vercel URLs, domains pending); the corporate site's branch page
   and the README/deployment status tables still say "deployment pending"
   and should be flipped once `app/lab/docs.harchsecurity.tech` actually
   serve 200.
3. ~~Cross-repo (for the cryptomap agent): `data/lab/PROVENANCE.md` still
   describes `graph.json` as provisional and the generator as v0.1.0~~ —
   **CLOSED 2026-12-06 (re-verified)**: `PROVENANCE.md` was rewritten by the
   cryptomap chantier 46 (2026-12-05) — graph.json documented as engine
   output since v0.2.0, generator v0.2.2, machine-enforced sync; the
   committed `graph.json` carries `engine: harch-crypto-engine/0.2.2`.
   The finding was stale, not the file.
4. ~~Cross-repo (for the cryptomap agent): README typo `(arch-crypto-engine`
   (missing "h")~~ — **CLOSED 2026-12-06 (re-verified at byte level)**: the
   line reads `([harch-crypto-engine](` — the `h` is present (`od -c` on
   README.md line 27). The reported "typo" was a display artifact of the
   audit shell output, not a file defect. No cryptomap change required.
5. Reconsider whether `harch-sentinel` (CTI division, live on GitHub
   Pages) should be mentioned in architecture.md's ecosystem context, or
   explicitly declared out of scope for the crypto branch.
