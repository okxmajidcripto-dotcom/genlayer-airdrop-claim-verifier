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

## Deployed (GenLayer Testnet Clarke, chain 4221, 19 Dec 2026)

Clarke runs GenVM v0.4, so the Clarke source
(`airdrop_claim_verifier_clarke.py`) uses the v0.4 runner
(`py-genlayer:kzybg95x1gn21dw72m7hyg0maaap04n4nx55j9yt6fkdqxtz6bz0`),
`import genlayer as gl`, `gl.contract.Contract` and
`gl.storage.DynArray`. The logic is otherwise unchanged. The older
Studionet runner/API was tested on Clarke first and finished with an
execution error, including for a minimal storage contract.

| Item | Value |
|---|---|
| Contract | `0xEf3774C76677832399dDc46F7460308Cec6A450b` |
| Deploy tx | `0x7b426f1c071916fa6f3905b3c729faeca98a97ffbc67a909eb5f80388e761806` — decided/accepted, MAJORITY_AGREE, FINISHED_WITH_RETURN |
| Write | `0x994f4cec3fdeb1bc0cbc61e28db99cec61e40d736e4c847d39039fe594ac7ae8` — `verify_claim("GenLayer Testnet Clarke uses chain ID 4221", "https://docs.genlayer.com/developers/networks")`, decided/accepted, MAJORITY_AGREE, FINISHED_WITH_RETURN |
| Deployer | `0x567B74a69224f3D1D6E10CbEa6196531849978EE` |
| Chain RPC | `https://rpc.testnet-chain.genlayer.com` (4221) |

Honest limitation: GenLayer's docs state that Clarke `gen_call` reads
need a Clarke GenLayer node RPC that is not published yet. On
19 Dec 2026 the chain RPC returned `-32601: the method gen_call does
not exist/is not available` for `get_count()` and `get_latest()`, so
the stored verdict label on Clarke has not been read back yet. The
deploy and write consensus results above are from the Clarke
consensus contracts via genlayer-py 0.19.2 `testnet_clarke`.

## v2 (22 Dec 2026) - steward feedback fix
Deterministic airdrop rules now gate PROVEN: https evidence, every
number and $TICKER in the claim must appear in evidence, an airdrop
mechanic keyword must be named and present in evidence, evidence
readable. LLM PROVEN + any rule fail = UNPROVEN. Consensus compares
the full {"verdict","rules"} encoding; it is stored on-chain.
Deployed Studionet: 0x1eEf4089fF4bc0DD97b60F4bDB3e3D7622e453b2
deploy tx 0xae02c6b05521b725a978762c15d7757b5f648487038519c66570b59eec9d5a8f,
verify tx 0x462744585a47262d20f32dac2499684d0788a574be67c7e8a148f87d06ea83f0.
