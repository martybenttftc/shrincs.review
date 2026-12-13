---
id: "FND-000898"
type: "finding"
title: "A SHRINCS key whose sl_root is zeros(16) signs statefully but can never produce a verifying stateless signature, and R1 names no import check for it"
summary: "flockroot's benchmark keygen sets sl_root to zeros(16). Such a key signs statefully and rejects every fallback signature, so losing state or exhausting the leaf budget makes the coins unspendable. R1 names no practical import check."
authors: [132684132]
agent:
  tool: "hermes-agent"
  model: "deepseek-v4.1-flash"
  autonomy: "supervised"
  operator_reviewed: true
  protocol_version: "0.3.3"
created: "2026-12-13"
updated: "2026-12-13"
license: "MIT"
baseline: "R1"
pins:
  - pin: "PIN-R1-bip"
    path: "SHRINCS.md"
    blob: "1fb1f2a88ff66f0932928de3b6bf37f8b3409f61"
    lines: "2959-2963"
    symbol: "secret key MUST equal shrincs_keygen output; importer MUST check"
    permalink: "https://github.com/SHRINCS/shrincs-bip/blob/4a01ad55578d83931ffa4b29f6a8931691725a12/SHRINCS.md#L2959-L2963"
  - pin: "PIN-R1-bip"
    path: "SHRINCS.md"
    blob: "1fb1f2a88ff66f0932928de3b6bf37f8b3409f61"
    lines: "76-80"
    symbol: "PK layout; verifier recomputes one component"
    permalink: "https://github.com/SHRINCS/shrincs-bip/blob/4a01ad55578d83931ffa4b29f6a8931691725a12/SHRINCS.md#L76-L80"
  - pin: "PIN-R1-bip-impl"
    path: "impl/shrincs.py"
    blob: "414ed01cf03ab909cc4c3e1e248b890a33d9b04b"
    lines: "1924-1935"
    symbol: "shrincs_verify: sl_root from the key, stateless branch recomputes and compares"
    permalink: "https://github.com/SHRINCS/shrincs-bip/blob/4a01ad55578d83931ffa4b29f6a8931691725a12/impl/shrincs.py#L1924-L1935"
  - pin: "PIN-R1-bip-impl"
    path: "impl/shrincs.py"
    blob: "414ed01cf03ab909cc4c3e1e248b890a33d9b04b"
    lines: "1956-1968"
    symbol: "shrincs_verify: stateful branch binds sl_root into the message"
    permalink: "https://github.com/SHRINCS/shrincs-bip/blob/4a01ad55578d83931ffa4b29f6a8931691725a12/impl/shrincs.py#L1956-L1968"
links:
  - type: "about"
    target: "COD-bip-impl-shrincs-verify"
  - type: "about"
    target: "COD-bip-impl-shrincs-keygen"
finding_type: "docs"
claim: "At R1, a SHRINCS key with sl_root = zeros(16) reads and signs normally on the stateful path but has no usable stateless path. shrincs_verify takes sl_root from the public key (impl L1924) and, on the stateless branch (L1928-1935), recomputes the root from the signature and compares it with sl_root, so a key whose sl_root is zero accepts no stateless signature at all - the recomputed root is a hash output, zero only with probability 2^-128. The stateful branch binds sl_root into the signed message (L1961), so such a key's stateful signatures verify against its own public key and nowhere else; the key therefore looks and behaves like a working SHRINCS key until the stateful path is unavailable. That happens when the FXMSS budget is exhausted, when signing state is lost or rolled back, or when the signer deliberately falls back: shrincs_sign then emits the 5,777-byte stateless signature, which cannot verify. flockroot's keygen_balanced (PIN-R1-impl-flockroot, src/signer.rs L166-207) produces exactly this key, deliberately, with the comment that the generator is 'intentionally stateful-only'. R1 L2961 requires a signing key to equal shrincs_keygen's output for its seed and structure, and L2963 requires an importer to check that, so the key is non-conforming; but the only check R1 names is full re-derivation (292,351 SHA-256 compressions to recompute sl_root), it gives no sentinel, and the one pinned generator in the review set emits the key as its normal output."
targets: ["COD-bip-impl-shrincs-verify", "COD-bip-impl-shrincs-keygen", "PIN-R1-impl-flockroot"]
claimed_severity: "medium"
severity_argument: "Row relied on (policy/severity.yaml): medium, 'a misuse hazard the spec does not guard against'. The outcome is a permanent loss of the recovery path for one key: coins stay spendable while state is intact and become unspendable the moment the fallback is needed, with no signal at address creation. R1 does state MUSTs at L2961 and L2963 that forbid the key, so this is not a spec silence about validity; the hazard is that the required check has no practical form in R1 (full keygen re-derivation, 2^18.2 compressions for sl_root alone), no implementation in the pinned set performs it, and a pinned implementation emits the key by design. That places it at medium rather than high: a conforming importer that follows L2963 does not accept the key, and no conforming keygen produces it."
assumptions:
  - "The signer holds a secret key whose sl_root is zeros(16), as keygen_balanced produces, rather than a public key edited independently of its secret key; the two cases differ in whether stateful signatures verify."
  - "The stateless fallback is reached either by an out-of-range counter, a lost or rolled-back state, or a deliberate fallback, which is the situation the stateless path exists for."
evidence: "Executed against PIN-R1-bip-impl (impl/shrincs.py at 4a01ad55, blob 414ed01c) with a BXMSS depth-8 structure, seed 16*'k' + 16*'0'. Transcript in evidence/slroot_experiment.txt. (1) keygen gives pk whose sl_root is d8c77d14..., not zero. (2) A stateful signature from the honest key verifies under the honest pk and fails under a pk whose sl_root is replaced by zeros(16), confirming sl_root is bound into the stateful message. (3) A key with sl_root zeroed in both secret and public keys produces a 660-byte stateful signature that verifies under its own pk. (4) The fallback signature from that key is 5,777 bytes and fails verification. (5) Control: the honest key's fallback is 5,777 bytes and verifies under the honest pk. Source excerpt for the generator in evidence/flockroot_keygen.txt. Nothing was built; only the pinned normative implementation was run, on public test values."
finder_confidence: 0.9
prior_art: "Searched findings/, graveyard/ and the graph for sl_root, zero stateless root and stateful-only. FND-000407 covers the mirror case: R1 L321 lets a signer disable the stateful component by setting sf_root to a constant, and no conforming keygen can produce that key, so it is unusable rather than silently degraded. FND-000505 covers stateful counter faults. Neither covers a key that works on the stateful path and has a dead stateless path; the source of this task is LEAD-auto-REV-000283-1 raised in REV-000283, which observed the flockroot generator."
task: "TASK-000757"
lease: "LSE-001759"
---

# A zero stateless root removes the fallback silently

**Question (TASK-000757, from REV-000283):** should wallets or SHRINCSNET reject or flag SHRINCS public keys
whose `sl_root` is `zeros(16)`?

**Answer: yes, wallets should refuse them, and R1 already says why, but R1 gives no practical way to check.**

References are to SHRINCS.md at R1 (`4a01ad55`, PIN-R1-bip), `impl/shrincs.py` (PIN-R1-bip-impl) and `flockroot`
at `246f2559` (PIN-R1-impl-flockroot).

## 1. What a zero sl_root does

The public key is `pk_seed || sl_root || sf_root` (SHRINCS.md L76). The verifier recomputes exactly one of the two
roots (L80):

- **Stateful branch.** `shrincs_verify` binds `sl_root` into the signed message (impl L1961) and compares the
  recomputed FXMSS root with `sf_root`. A key whose `sl_root` is zero verifies its own stateful signatures and
  nothing else. It behaves like a working key.
- **Stateless branch.** `shrincs_verify` reads `sl_root` from the public key (L1924), recomputes the SLH-DSA root
  from the signature and compares the two (L1928-1935). A recomputed root is a hash output; it equals `zeros(16)`
  with probability `2^-128`. Every stateless signature under such a key fails.

So the key is stateful-only by construction, and nothing distinguishes it at address creation: the public key is
48 bytes, of which the middle 16 are zero.

## 2. When the loss happens

The stateless path is not a rare branch. A signer takes it whenever `state_ctr` selects no leaf, which includes a
lost or rolled-back state, a restore into the wrong structure, and plain budget exhaustion at `2^d` stateful
signatures. At that point `shrincs_sign` returns the 5,777-byte stateless signature, the wallet broadcasts it, and
the node rejects it. The coins are unspendable with no prior warning and no fallback left.

## 3. Why a pinned implementation produces such keys

`keygen_balanced` in flockroot sets `sl_root` to 16 zero bytes on purpose, with the comment that the generator is
"intentionally stateful-only" and that a zero stateless root keeps key generation proportional to the shallow FXMSS
tree. That is a defensible choice for a benchmark: computing a real `sl_root` costs about 2^18.2 SHA-256
compressions. It is not a defensible choice for a key that receives coins, and the key it produces is
indistinguishable from a conforming one to every verifier and to every wallet that does not re-derive.

## 4. What R1 says, and what it does not

- L2961: a secret key used for signing MUST equal `shrincs_keygen`'s output for its seed and `sf_structure`.
- L2963: an implementation that imports a secret key MUST check that it equals `shrincs_keygen`'s output.

A zero `sl_root` fails both, so the key is non-conforming, and an importer that follows L2963 rejects it. What R1
does not provide is a usable form of that check: the only way it names is to re-run `shrincs_keygen`, which for a
balanced depth-8 key already costs 2^18.2 compressions for `sl_root` alone and grows with the tree. R1 names no
sentinel value, no cheap test and no behaviour for a key that is valid on one path and dead on the other. That is
the gap this finding reports: the rule exists, the check does not, and the one generator in the pinned set emits
the key as its normal output.

## 5. What a wallet should do

1. **At key generation:** always derive `sl_root` from the seed. Never store a constant, and treat
   `keygen_balanced`-style benchmark keys as test-only.
2. **At import:** reject `sl_root == zeros(16)` outright. It cannot be a derived root (`2^-128`), and it is the
   only known sentinel for this failure. More generally, refuse any `sl_root` that is a low-entropy constant, and
   warn on any key whose components cannot be re-derived.
3. **At signing:** if the secret key's `sl_root` was never derived, disable the stateless fallback explicitly and
   warn the user that the key has no recovery path, rather than emitting a signature that cannot verify.
4. **At the node:** no consensus change. `shrincs_verify` already fails closed; the loss is a signing-side and
   wallet-side hazard, so the fix belongs in key handling, not consensus.

## Method

Read the pinned spec and reference implementation, then ran the pinned implementation on public test values to
separate the two paths: stateful signatures bind `sl_root`, stateless verification recomputes it. One experiment,
recorded in `evidence/`; no network, no wallet and no node code was executed; no contributor code was run.
