# ADR-E002 — The engine is Python, standard-library only

- **Status:** accepted (2026-12-03; carried over from the Chantier 30 prototype)

## Context

The engine inventories cryptographic assets: it shells out to `openssl`,
speaks TLS with the standard `ssl` module, parses JOSE artefacts, and
regex-scans source files. It must run on consultants' machines, in CI, and
eventually in client environments where install footprints matter.

## Decision

`harch-crypto-engine` is a Python 3.9+ package with **zero third-party
dependencies**. Requirements: a Python interpreter and an `openssl` binary
(`ssh-keyscan` optional). Packaging via `pyproject.toml` + setuptools; CLI
entry point `harch-crypto`.

## Consequences

**Positive**
- Reviewable: the entire engine is stdlib; a security reviewer can audit it
  without evaluating a dependency tree. For a defensive security product,
  this is a feature, not a limitation.
- Portable: runs anywhere Python runs; no pip-resolution failures on
  client infrastructure.
- The deterministic design (pure functions, fixed weights) makes the
  engine's behavior a specification the application can port and test
  against (ADR-E003).

**Negative / costs**
- No `cryptography` library means parsing relies on the `openssl` CLI's
  text output — stable but not a library contract; the collectors tolerate
  parse failure gracefully (record `unknown`, never crash).
- Some advanced discovery (PKCS#12 walking, HSM enumeration) would benefit
  from real libraries; deferred until a real engagement requires them.

**Alternatives considered**
- Python + `cryptography` (rejected for v0: dependency footprint on client
  machines; revisit if a collector needs X.509 object-level parsing).
- Rust/Go binary (rejected for v0: harder for clients to audit, slower to
  evolve the knowledge base; the workload is I/O-bound, not CPU-bound).
