# Provenance

- Built: 2026-12-10, OUROBOROS LAP176.
- Lever: F5-T1+T2 fused (strict DSSE-style receipt verification kernel), ranked #1 by both estate model benches (Kimi Pro, Nemotron).
- Method: authored by the Vibe web CTO seat; unit-tested on device (python 3.12.10) before push; CI gate: unittest discover + py_compile + selfcheck on Python 3.11/3.12.
- Honesty: HMAC-SHA256 built-in verifier (a MAC, not an asymmetric signature); estate-dsse-v1 profile is fully specified in-repo, no byte-level interop claim against securesystemslib DSSE; record integrity only, no semantic-truth claim.
