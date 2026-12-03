# Operations runbook

*The recurring procedures of the ecosystem. Everything here is
reproducible from a clean clone.*

## Regenerate the demo dataset (engine → application)

```bash
git clone https://github.com/HarchCorp/harch-crypto-engine
git clone https://github.com/HarchCorp/harch-cryptomap
cd harch-cryptomap
./scripts/refresh_demo.sh ../harch-crypto-engine
# → regenerates data/lab/, then runs the parity tests
# → commit + push if green
```

## Run the engine's tests

```bash
cd harch-crypto-engine
python3 -m unittest discover -s tests   # 38 unit tests (engine + dependency graph)
python3 lab/selftest.py                 # 31-check full pipeline on lab fixtures
```

## Run the application's checks

```bash
cd harch-cryptomap
bun install
bun run test          # parity + determinism
bun run lint          # eslint
bun run typecheck     # tsc --noEmit
bun run build         # production build
```

## Release a new engine version

1. Change the knowledge base or weights **with the publication cited** in
   the pull request (methodology change control).
2. Bump `ENGINE_VERSION` / `pyproject.toml` / `CHANGELOG.md` together.
3. CI green (unit + selftest on 3.9–3.12).
4. Merge; tag `vX.Y.Z` (signed).
5. Regenerate the demo dataset (above) — parity tests will fail in the
   application until its TS port matches; update the port in the same
   change window.
6. Update `methodology/risk-engine.md` here in the same release.

## Run the lab's experiments

```bash
cd harch-crypto-lab
python3 experiments/sieve_and_primality/sieve_and_primality.py
python3 experiments/records_table/records_table.py
```

Protocol: `experiments/EXPERIMENT_PROTOCOL.md`. New experiments land by
pull request stating the concept illustrated and why the form has no
capability against real deployments.

## Corporate site update cycle

The corporate site (`harch-security`) auto-deploys to production from
`main`. The gate before every push:

```bash
bash scripts/test_build.sh        # 296 pages, EN/FR parity
python3 scripts/e2e_chantier30.py # 51 checks (branch pages, service, mesh)
```

Branch-page changes additionally get a VLM visual audit pass (house
convention since Chantier 31).

## Incident / rollback

- Any Vercel project: instant rollback to the previous deployment
  (per-project; the corporate site is never affected by the others).
- Engine: pin the previous tag; the application's committed dataset
  remains valid for the port of that version (parity is dataset-bound).
