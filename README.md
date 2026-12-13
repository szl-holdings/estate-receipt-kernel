# estate-receipt-kernel

**REPOSITORY FROZEN** - This repository is **frozen** as of commit `9b28a0453184792c4b2605721c0aebaae44bb983`.

The canonical implementation now lives in **governed-receipt-spec** at [`estate_kernel.py`](https://github.com/szl-holdings/governed-receipt-spec/blob/edb06f7ecd007ea46da96dcc7ae53aae7dc741da/estate_kernel.py) (merged via [PR #80](https://github.com/szl-holdings/governed-receipt-spec/pull/80), commit `edb06f7ecd007ea46da96dcc7ae53aae7dc741da`).

**Byte-for-byte equivalence verified**: the ERK `kernel.py` (git blob `b6c2fcca514f6dca092c67c62018ffc76d7f42b1`) and the GRS `estate_kernel.py` are identical at the git-object level.

**No further development will occur here.** The frozen code remains runnable and reviewable in place for audit purposes. Allowed: freeze-notice documentation, security advisories pointing at the canonical GRS module, archival links. Prohibited: any behavioral change, new features, refactors, semantic dependency updates, code removal, interop/deployment/consumer claims, re-licensing.

**Honest limits**: this kernel provides **record integrity only** via HMAC-SHA256 (a MAC, not a digital signature). It does **not** claim DSSE/in-toto wire-format interoperability, deployment authorization, or consumer attestation.

**License**: Apache-2.0, Copyright 2026 SZL Holdings. Provenance: LAP176, F5-T1+T2 lever.


Strict, fail-closed receipt verification kernel for the SZL Holdings estate.

## Scope and data boundary

The kernel provides record integrity only for strict, fail-closed receipt verification and does not establish the semantic truth of any predicate. Clinical use and clinical-data handling are UNKNOWN; the excerpt does not state that the repository is non-clinical or synthetic-only, and it states no patient-data or PHI policy.

## Scope (honest)

- Envelope verification under the `estate-dsse-v1` profile: DSSE-inspired, fully specified in `kernel.py`, pinned by golden test vectors. **No byte-level interop claim** against securesystemslib DSSE.
- Typed statements (`estate-statement/v1`) with an allowlisted predicate set, in the spirit of in-toto.
- Content-addressed subject binding: a subject digest is the sha256 of the named content.
- `ESTATEv1` hash chain: `h_i = H("ESTATEv1" || h_{i-1} || canonical(event_i))`.

## Doctrine

- **Fail-closed.** Every defect raises `Deny` with a machine-readable reason. The kernel never passes silently.
- The built-in verifier is **HMAC-SHA256, a MAC, not an asymmetric signature**. Asymmetric verifiers (Ed25519/ECDSA) plug in via `verify_signature=`.
- This kernel establishes **record integrity only**. It does not establish the semantic truth of any predicate.
- CPU reference. No performance claim.

## Usage

```python
import kernel

key = b"..."  # secret; MAC key for the built-in verifier
env = kernel.make_envelope(stmt, "k1", key)
result = kernel.verify_envelope(env, kernel.hmac_verifier({"k1": key}))
assert result.status == "VERIFIED"
```

## Tests

`python -m unittest discover -s tests -v`

## Provenance

Built during the OUROBOROS estate audit program (LAP176) from the F5-T1+T2
lever (strict receipt verification kernel), ranked first by both estate
model benches. Apache-2.0.



## What this is NOT

- It is not under further development; the repository is frozen, and behavioral changes, new features, refactors, semantic dependency updates, code removal, and re-licensing are prohibited.
- It is not a digital-signature scheme; the built-in verifier uses HMAC-SHA256, a MAC, while Ed25519 or ECDSA verifiers can plug in through `verify_signature=`.
- It does not claim DSSE/in-toto wire-format interoperability or byte-level interoperability with securesystemslib DSSE.
- It does not provide deployment authorization or consumer attestation.
- It is a CPU reference and makes no performance claim.
