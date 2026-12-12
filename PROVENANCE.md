# Provenance

- Built: 2026-12-10, OUROBOROS LAP176.
- Lever: F5-T1+T2 fused (strict DSSE-style receipt verification kernel), ranked #1 by both estate model benches (Kimi Pro, Nemotron).
- Method: authored by the Vibe web CTO seat; unit-tested on device (python 3.12.10) before push; CI gate: unittest discover + py_compile + selfcheck on Python 3.11/3.12.
- Honesty: HMAC-SHA256 built-in verifier (a MAC, not an asymmetric signature); estate-dsse-v1 profile is fully specified in-repo, no byte-level interop claim against securesystemslib DSSE; record integrity only, no semantic-truth claim.


---

## Freeze Addendum (2026-12-12)

**Repository status**: FROZEN at commit `9b28a0453184792c4b2605721c0aebaae44bb983` (main HEAD, unchanged since import).

**Canonical source**: governed-receipt-spec `estate_kernel.py` at commit `edb06f7ecd007ea46da96dcc7ae53aae7dc741da` (PR #80).

**Git-object identity**: verified byte-identical via staged blob comparison.
- ERK `kernel.py` blob: `b6c2fcca514f6dca092c67c62018ffc76d7f42b1`
- GRS `estate_kernel.py` blob: `b6c2fcca514f6dca092c67c62018ffc76d7f42b1`

**GRS-local additions (not in ERK)**:
- `estate_boundary.py` - bounded parser
- `verify_estate.py` - CLI verifier (label: `VERIFIED (estate-dsse-v1; HMAC-SHA256; record integrity only)`)
- Tests, `docs/estate-receipt-kernel.md`
- `conformance/estate-kernel-source.json`
- `conformance/estate-kernel-qualification.json`

**License**: Apache-2.0, Copyright 2026 SZL Holdings.
**Provenance**: LAP176, F5-T1+T2 lever. Freeze authored by the nemotron worker seat (manual labor, owner directive 2026-12-12), path and date corrections applied by the implementing seat.

**No deployment, consumer, or authorization evidence is claimed.** This freeze is documentation-only; no code is disabled or removed.
