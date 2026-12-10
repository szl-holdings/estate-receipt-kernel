# estate-receipt-kernel

Strict, fail-closed receipt verification kernel for the SZL Holdings estate.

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
