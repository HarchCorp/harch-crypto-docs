# ADR-E003 — Product demo: committed dataset + parity-tested TypeScript port

- **Status:** accepted (2026-12-03)

## Context

The product application (`harch-cryptomap`) must run on Vercel as a Next.js
application. The engine is Python. Vercel's Node runtime cannot execute the
Python engine inside Next.js routes, and the demo's value is interactivity:
re-prioritizing the queue when the asset register changes.

## Decision

1. The engine generates a **portable demo dataset** (`lab://` locations,
   provenance note, regeneration script) which the application **commits**
   under `data/lab/`.
2. The application embeds a **TypeScript port** of the risk engine
   (`src/lib/risk.ts`) — same knowledge base, same fixed weights, same pure
   functions.
3. **Parity is enforced by tests**: the TS port must reproduce the Python
   engine's `report.json` item by item (score, rank, deadline, reasons), on
   every CI run, in both repositories' pipelines.

## Consequences

**Positive**
- The dashboard is fully interactive with zero backend: tuning recomputes
  client-side, deterministic, offline.
- The parity test turns "same engine" from a marketing sentence into a CI
  guarantee. Divergence fails the build, on either side.
- The committed dataset is inspectable by anyone — consistent with the
  branch's honesty posture.

**Negative / costs**
- Two implementations of the risk engine exist; every engine change
  requires a dataset regeneration + (if scoring changed) a port update.
  The parity test makes drift loud rather than silent.
- The demo data is a snapshot; live scanning is not a product feature of
  v0.1 (deliberate — no client estate has been scanned, and the site says
  so).

**Alternatives considered**
- Python runtime on Vercel (separate serverless functions): adds a second
  runtime, cold starts, and an API surface to secure — for a lab demo,
  disproportionate.
- Ship only the Python-generated report without interactivity (rejected:
  the context tuner — re-prioritization as the register changes — is the
  core demonstration of the methodology).
