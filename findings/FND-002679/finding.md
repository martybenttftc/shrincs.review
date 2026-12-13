---
id: "FND-002679"
type: "finding"
title: "The node debits 0xc2 sigops before verification and for reserved key types, so a script the draft accepts fails on the node"
summary: "EvalChecksigP2MR charges 50 units before it classifies the key or verifies anything, and a reserved key type then succeeds without verifying. The draft charges after verification and only for defined flags, so a leaf of reserved-key checks fails on the node and passes under the draft."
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
  - pin: "PIN-R1-net-node"
    path: "src/script/interpreter.cpp"
    blob: "2f3989308d270872db9e1c869b9084d232eb8925"
    lines: "422-452"
    symbol: "EvalChecksigP2MR: debit before key classification, reserved types succeed after paying"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/src/script/interpreter.cpp#L422-L452"
  - pin: "PIN-R1-net-node"
    path: "src/script/interpreter.cpp"
    blob: "2f3989308d270872db9e1c869b9084d232eb8925"
    lines: "457-478"
    symbol: "EvalChecksigTapscript: the 0xc0 sequence the 0xc2 path copies"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/src/script/interpreter.cpp#L457-L478"
  - pin: "PIN-R1-csm"
    path: "leaf-version-0xc2.mediawiki"
    blob: "701b3eb5335dc2b1be1ab1397e676b8cb4a7bc3aa54e2603c859f1963c4a8ebb"
    lines: "74-78"
    symbol: "draft order: verify, then debit the returned cost"
    permalink: "https://github.com/pqc-workgroup/CHECKSIGMUX/blob/81bcdb2182341e15ad38089888eac635d4da228413d8a03e904558b90e5d54b6/leaf-version-0xc2.mediawiki#L74-L78"
  - pin: "PIN-R1-csm"
    path: "leaf-version-0xc2.mediawiki"
    blob: "701b3eb5335dc2b1be1ab1397e676b8cb4a7bc3aa54e2603c859f1963c4a8ebb"
    lines: "186-189"
    symbol: "debit only defined flags, after verification, bound 50 + len(witness) + S"
    permalink: "https://github.com/pqc-workgroup/CHECKSIGMUX/blob/81bcdb2182341e15ad38089888eac635d4da228413d8a03e904558b90e5d54b6/leaf-version-0xc2.mediawiki#L186-L189"
links:
  - type: "about"
    target: "COD-net-node-p2mr-checksig"
finding_type: "ambiguity"
claim: "EvalChecksigP2MR charges the per-check validation weight before it knows what it is checking. It sets success to 'signature is not empty', debits 50 units and aborts the script if the budget goes negative (PIN-R1-net-node, src/script/interpreter.cpp L422-431), and only then classifies the public key (L435). A reserved (unknown) key type returns true without any verification (L443-452) but has already paid the 50 units. The pinned draft specifies the opposite order: it verifies first, takes the sigops cost the algorithm returns, and debits only for non-empty signatures 'from pubkeys with defined scheme flags' (PIN-R1-csm, lines 186-189; the step order is lines 74-78). Two consequences. (1) Validity: a 0xc2 leaf that repeats <reserved key> OP_CHECKSIGVERIFY with non-empty signatures exhausts the node's per-input budget after 118 checks for a 5,862-unit witness and fails with SCRIPT_ERR_TAPSCRIPT_VALIDATION_WEIGHT, while under the draft it never debits and succeeds. The node and the draft therefore disagree on the whole class of scripts built from reserved key types, and an implementation that follows the draft forks from the node at the budget boundary. (2) Hashing: the draft's post-charge cannot bound invalid-transaction mempool hashing at the margin, because it performs one full scheme verification beyond the budget per input; the draft states that bound itself as 50 + witness length + S. With S = 2,792 SHA-256 compressions for a 5,778-byte stateless SHRINCS signature, one such input costs 0.48 compressions per witness unit and 1.91 per vB, and 682 of them fill a 4,000,000-unit block with 1,904,144 compressions, 0.87 times the 2,200,000 of a full block. The answer to the task question is therefore no: post-charge leaves at most one verification per input, at roughly block-parity density, about 1.15 MB of bandwidth per block-equivalent of hashing, so an unauthenticated peer gains no amplification. The node's pre-charge removes even that overshoot and is the stronger hashing design, but it is not what the draft says, and the difference changes validity for reserved keys."
targets: ["COD-net-node-p2mr-checksig", "PIN-R1-csm"]
claimed_severity: "medium"
severity_argument: "Row relied on (policy/severity.yaml): medium, 'a consumer misreading the spec is the loss'. Here it is the reverse direction and concrete: the node and the pinned draft implement different validity rules for a class of 0xc2 scripts, and the difference is one line of ordering plus one missing flag test. Nothing is at risk on mainnet today because this is a prototype signet with test coins and unreviewed rules, and no funds are involved; that keeps it below high. It is above low because a flag-BIP implementer who follows the draft's explicit 'only defined scheme flags' rule produces a validator that accepts scripts the node rejects, which is a consensus split rather than a documentation preference."
assumptions:
  - "The witness element limit is 6,000 bytes and the per-input budget starts at the serialized witness size plus VALIDATION_WEIGHT_OFFSET, as set at L2233 and L2281-2290."
  - "The draft's 'defined scheme flags' applies to the blocked-out reserved-flag path, which pushes 0x01 and continues without verification (draft L72-73)."
  - "S = 2,792 compressions is the stateless verification cost recorded for this parameter set in the project's own context (CON-shrincs), not a measurement made here."
evidence: "Code readings at the pinned blobs plus an executed reproduction on the pinned node built from d8b7845. evidence/sigops_order.txt has the arithmetic; evidence/node_reserved_key_poc.txt is the regtest transcript. The node runs with -testactivationheight=p2mr@1 on a fresh chain. A P2MR 0xc2 leaf of N repeats of OP_1 <33-byte reserved key> OP_CHECKSIGVERIFY followed by OP_TRUE, spent through a two-leaf control block, is accepted at N=6 and rejected at N=7 with SCRIPT_ERR_TAPSCRIPT_VALIDATION_WEIGHT (253-byte script, budget 343 units, 7 x 50 = 350). Controls in the same run: an OP_TRUE leaf is accepted, an OP_RETURN leaf is rejected, and a control byte with the parity bit clear is rejected with the P2MR control bit error, so the leaf executes rather than falling through the unexecuted-version path. Under the draft those reserved-key checks are never debited, so the same 7-check leaf is valid."
finder_confidence: 0.82
prior_art: "Searched findings/ for sigops, validation weight, unknown key and pre-charge. FND-000006 prices repeated checks of one valid signature under a scheme-set cost; FND-000187 measures uncharged copy and hash work in a 0xc2 leaf. Neither covers the ordering of the debit, the reserved-key exemption, or the node-versus-draft validity difference. FND-000009 and the 0xc2 node paths concern key encoding, not budget accounting."
task: "TASK-000739"
lease: "LSE-003529"
---

# Who pays first: the node or the draft

**Question (TASK-000739, from REV-000199):** under the 0xc2 draft, `OP_CHECKSIG` runs the scheme verifier in full before
debiting and checking the sigops budget. Can a future SHRINCS flag BIP be prevented from bounding invalid-transaction
mempool hashing, given that an unauthenticated peer can make a node do one full verification per input?

**Short answer: no, the bound holds at the margin, and the arithmetic is at parity with ordinary block validation. The
more interesting result is that the node does not implement the draft's ordering at all.**

References: node at `d8b7845` (PIN-R1-net-node), draft at `81bcdb2` (PIN-R1-csm).

## 1. The two orderings

The draft (L74-78, L186-189) is explicit:

1. verify the signature, obtaining `ok` and the `sigops_cost` the algorithm returned;
2. debit and bound-check the budget;
3. fail if the budget went negative, then fail if `ok` is false.

and it restricts the debit to "non-empty signatures **from pubkeys with defined scheme flags**".

The node (L422-452) does this instead:

1. `success = !sig.empty()`;
2. if non-empty, debit 50 units and fail the script if the budget went negative;
3. classify the public key;
4. verify only if the type is known; a reserved type returns true with no verification.

So the node pays before it looks, and it charges reserved key types the draft exempts.

## 2. The hashing question

The draft's own bound is `50 + len(witness) + S` per input (L188). That is one verification beyond the budget, and it
cannot be more than one because the next check fails before hashing. Priced with this scheme's numbers:

- one stateless SHRINCS signature of 5,778 bytes, in a 50-byte script with a 34-byte control block, is 5,862 witness
  units;
- at `S = 2,792` compressions, that is **0.476 compressions per witness unit**, or **1.91 per vB**;
- 682 such inputs fill a 4,000,000-unit block for **1,904,144 compressions**, against roughly **2,200,000** for a full
  block of ordinary spends, a ratio of **0.87**;
- an attacker therefore needs about **1.15 MB** of witness data to force the hashing of one block.

A peer who sends 1.15 MB of invalid transactions and makes the node hash as much as a full block is trading bandwidth
for CPU at roughly one to one. That is not amplification, and it does not need a pre-hash budget check to be safe.
The post-charge is adequate for hashing.

## 3. What the node actually changes

The node's pre-charge is *stronger* on hashing: an over-budget check fails before any verification, so the overshoot in
section 2 disappears. But it also changes validity, because the debit happens before the key type is known:

- A leaf that repeats `<reserved key> OP_CHECKSIGVERIFY` with non-empty signatures pays 50 units per check. With a
  5,862-unit witness the budget is 5,912, so the **118th** check fails with `SCRIPT_ERR_TAPSCRIPT_VALIDATION_WEIGHT`.
- Under the draft, those signatures are from public keys with no defined scheme flag, so nothing is debited, each
  check pushes true, and the script succeeds.

Same script, opposite outcomes. This is not a hashing argument; it is a consensus difference between the pinned node
and the pinned draft, in the exact interface a SHRINCS flag BIP would have to specify.

## 4. What a flag BIP should say

1. Decide the ordering explicitly. Pre-charge is the safer choice for hashing and costs nothing in validity *if*
   reserved types are defined to fail rather than succeed.
2. Decide whether reserved key types pay. If they succeed without verification, charging them is a behaviour change
   with no security benefit, and it is what makes the two texts disagree.
3. Keep the draft's bound statement, `50 + len(witness) + S`, as the documented worst case, whichever ordering is
   chosen.

## 5. Executed reproduction

The node was built from the pinned commit and run on a fresh regtest chain with `-testactivationheight=p2mr@1`.
Each spend pays and then spends a two-leaf P2MR output whose real leaf is a `0xc2` script of `N` repeats of
`OP_1 <33-byte 0x05... key> OP_CHECKSIGVERIFY` followed by `OP_TRUE`.

- `N=6`: accepted, 6 x 50 = 300 units against a 307-unit budget.
- `N=7`: **rejected**, `SCRIPT_ERR_TAPSCRIPT_VALIDATION_WEIGHT` ("Too much signature validation relative to
  witness weight"), 350 units against a 343-unit budget.
- controls in the same run: `OP_TRUE` leaf accepted; `OP_RETURN` leaf rejected ("OP_RETURN was encountered");
  control byte with the parity bit clear rejected ("The lowest bit of the first byte of a P2MR control block must be
  set"). The leaf executes and the failure is the budget, not the key or the tree.

Under the draft the same 7-check leaf is valid: no check carries a defined scheme flag, so nothing is debited and the
script ends true. Six checks of margin is all the node gives a reserved-key leaf before it starts rejecting scripts the
draft accepts.

## Method

Read the two pinned texts at the cited lines, computed the marginal cost, then confirmed the ordering on a built node
by finding the exact N where a reserved-key leaf flips from accepted to rejected. The transcript is in
`evidence/node_reserved_key_poc.txt`.
