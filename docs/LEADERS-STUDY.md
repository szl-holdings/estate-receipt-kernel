# LEADERS-STUDY: estate-receipt-kernel (tranche t12, 2026-12-10)

Status: PROPOSE-ONLY research card. This file is a study proposal, not an approved plan and not an implementation. Nothing here authorizes any change to this repository. Merge or close is an owner decision. Scope: public-surface study (GitHub + published standards). Detection rule: every technique carries a source + an applicability test. Unverifiable claims are marked unverified and are not adopted.

## Repository under study (measured 2026-12-10)

estate-receipt-kernel: strict, fail-closed receipt verification kernel for the SZL Holdings estate. Self-labels (verbatim, requester-supplied from the README): "Strict, fail-closed receipt verification kernel for the SZL Holdings estate. Scope (honest): Envelope verification under the estate-dsse-v1 profile: DSSE-inspired, fully specified in kernel.py, pinned by golden test vectors. No byte-level interop claim against securesystemslib DSSE. Typed statements (estate-statement/v1) with an allowlisted predicate set, in the spirit of in-toto. Content-addressed sub[structures...]" (quote truncated at capture, truncation disclosed). No docs/ existed at qualification time (fresh raw root listing 2026-12-10: .github, LICENSE, NOTICE, PROVENANCE.md, README.md, kernel.py, tests); no study of any name existed; 0 open PRs (raw: {"result":[]}).

## Domain leaders (receipt verification / supply-chain attestation)

L1. IETF Enforcement Attestation Receipts for AI Inference Decisions. Source: https://www.ietf.org/archive/id/draft-chueayen-attestation-receipts-02.html (estate round-2 pack, Cluster A/H). Absorb candidate: alignment mapping of enforcement decisions as signed receipts onto estate-statement/v1 typed statements. Test: the kernel verifies a signed enforcement-decision statement under the estate-dsse-v1 profile with no policy-semantics change (fail-closed behavior unchanged).
L2. DSSE PAE byte-stability. Source: https://github.com/secure-systems-lab/dsse/blob/master/protocol.md (estate round-2 pack). Absorb candidate: frozen canonical byte vectors for the estate-dsse-v1 envelope, pinned by the repo's existing golden-test battery. IMPORTANT HONESTY BOUND: the repo self-labels "No byte-level interop claim against securesystemslib DSSE"; this absorb candidate is about the estate's OWN canonical serialization stability, NOT any interop claim against upstream DSSE. Test: byte-identical re-serialization of every envelope shape covered by golden vectors.
L3. in-toto attestation spec (OUTSIDE-PACK SOURCE, flagged per doctrine: public standard, not in the estate round packs; repo self-labels "in the spirit of in-toto"). Absorb candidate: predicate-name allowlist governance for estate-statement/v1. Test: an unknown predicate name fails closed, never silently accepted.
L4. COSE/CWT-shaped receipt bridge (source: estate round-4 pack - "map our append-only hash chain to COSE/CWT-shaped receipts ... version a bridge, never rewrite"). Absorb candidate: a versioned bridge sketch mapping estate statements to COSE/CWT shapes alongside the existing chain. Test: bridge output verifies under both shapes without mutating the existing chain bytes.
W1. (watch only, applicability test unrunnable from this surface) securesystemslib DSSE byte-level interop: the repo self-labels NO byte-level interop claim; running upstream conformance suites is external-contact, owner-gated. Watch item, not adopted.

## UNAPPROVED absorb candidates (none approved by this card)

A1. IETF enforcement-receipt alignment mapping (L1). A2. Canonical byte-vector freeze via existing golden tests (L2, estate-internal stability only). A3. Predicate-allowlist fail-closed governance (L3). A4. COSE/CWT bridge sketch (L4). A5. (watch) upstream DSSE interop, owner-gated.

## Honest gaps

The upstream securesystemslib DSSE interop is explicitly NOT established (repo self-label; watch item W1). The IETF draft is an internet-draft, not a ratified standard; alignment is semantic, not conformance. Golden-test coverage of every envelope shape is a repo claim, not re-run by this study. Energy/carbon: UNAVAILABLE (not measured). This study is UNSIGNED and is not an authorization artifact, not a merge approval. Observations are same-day and can drift; re-verify before any use.

## Doctrine preserves

Fail-closed stays the default. MEASURED-only claims. NO_RANKING. Byte-stability of the estate profile is a correctness property, never an interop or performance claim. Research pilot only; this card creates no obligation and no deadline.
