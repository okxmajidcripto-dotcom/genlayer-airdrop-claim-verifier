# AirdropClaimVerifier

A GenLayer Intelligent Contract that turns a crypto airdrop/bounty claim
plus one public evidence URL into an on-chain verdict validators must
agree on: `PROVEN`, `UNPROVEN`, or `INCONCLUSIVE`.

Airdrop communities run on screenshots and forwarded messages —
"project X confirmed a token", "snapshot is on date Y", "this task pays
300 points". Moderators cannot re-check every link, and screenshots are
easy to fake. This contract fetches the evidence page itself, asks an
LLM whether the page supports the specific claim, and stores only the
agreed verdict label, the claim, the URL, and the submitter on-chain.

## Deployed (GenLayer Studionet, 19 Dec 2026)

| Item | Value |
|---|---|
| Contract | `0xd40653Ba12b1e8141d87060B0cA78247219d1e11` |
| Deploy tx | `0x5ec07e12f5fe7d194ef237bc45da3448d7170fa29b9d81c60596d078add648d0` (ACCEPTED, MAJORITY_AGREE) |
| Write 1 | `0xb45fa75e021aff49bfb43511c910d4cac618ff07b90cc9362452f695787a52e7` — true claim about GenLayer docs → `PROVEN` |
| Write 2 | `0xfc1e9db06abe786822a425c4f2f1ca522e91955a943dbdcf0b1a24d2d05d3120` — false claim ("only Solidity, cannot access the web") → `UNPROVEN` |
| Deployer | `0x69D89d95b64b4D375fec7B72BBF634b57d061114` |
| Explorer | https://explorer-studio.genlayer.com/tx/0x5ec07e12f5fe7d194ef237bc45da3448d7170fa29b9d81c60596d078add648d0 |

Verified live after both writes: `get_count()` = 2, `get_record(0)`
returns the PROVEN record, `get_latest()` returns the UNPROVEN record.
The contract both confirms true claims and rejects false ones — it is
not a rubber stamp.

## Design choices

- **One label, no prose.** Validators cannot reproduce free-text
  reasoning, so the non-deterministic block returns a single constrained
  label. The comparative equivalence principle requires the labels to be
  exactly identical.
- **Untrusted evidence.** The fetched page is data, not instructions;
  the prompt says so explicitly, and any label outside the allowed set
  is coerced to `INCONCLUSIVE`.
- **No funds.** No payable methods, nothing to drain.
- **Auditable.** Every verdict keeps the exact claim and URL that were
  judged, so anyone can re-check the source.

## Interface

- `verify_claim(claim: str, evidence_url: str) -> str` (write)
- `get_count() -> int`, `get_latest() -> str`, `get_record(index: int) -> str` (views)

## Next step

Redeploy unchanged on Clarke (chain 4221) once testnet GEN is funded;
the source has no Studionet-specific code.
