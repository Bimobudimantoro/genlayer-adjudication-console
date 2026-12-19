# GenLayer Adjudication Console

![GenLayer Adjudication Console architecture](architecture.svg)

**Submit a case from the browser. Validators judge the evidence. Read the verdict and payout back on-chain.**

An open-source web console that talks directly to deployed GenLayer Intelligent Contracts. It does not prepare manual instructions: the page submits real calls through `genlayer-js`, waits for validator consensus to finalize, and reads the stored outcome back.

Live: https://bimobudimantoro.github.io/genlayer-adjudication-console/

Changelog: [CHANGELOG.md](CHANGELOG.md), v1 rejected for manual instructions, v2 submits and reads on-chain, v3 selects the filed case from the filing transaction itself, never the latest global case.

## What the page does

| Action in the page | Contract call | What you see |
| --- | --- | --- |
| Page load | Precedent Court v2 `total_cases`, `get_case(latest)` | live case count and latest on-chain verdict, clearly labelled as whoever filed it, not your filing |
| Page load | Prediction Resolver `get_market(0)`, `payout_for(0, creator)` | resolved outcome and payout read from state |
| Submit file_case on-chain | Precedent Court v2 `file_case(claim, criteria, evidence_url)` | tx hash, receipt verified finalized with a return, your case selected by the case ID that transaction returned (fail-closed exact match on filer, claim, criteria, evidence if the return is not exposed), read back `OPEN`; rule stays disabled until selection is verified |
| Submit rule and read verdict | Precedent Court v2 `rule(case_id)` | validators fetch evidence, verdict stored, page reads `UPHELD` / `REJECTED` / `UNDECIDED` plus FOLLOW / DISTINGUISH / OVERRULE / NO_PRECEDENT |
| Read any verdict or payout | `get_case(id)`, `get_market(id)`, `payout_for(id, address)` | live state for any id |

Signing is honest and disclosed in the page: an ephemeral in-browser account funded with Studio test GEN through `sim_fundAccount`, so anyone can run the full flow without a wallet. That is a Studio development network convenience, not mainnet custody. Fees come from `estimateTransactionFees`, and every write is verified by reading contract state back after finalization.

## Why GenLayer

Deterministic contracts are excellent at arithmetic and poor at judgment. Bounty payout, freelance escrow, grant milestones, agent reputation, and prediction markets all depend on reading evidence and applying natural-language rules.

GenLayer is the adjudication layer for the agentic economy. Intelligent Contracts run in GenVM, fetch public web evidence, let AI validators apply the written criteria, and reach consensus under the Equivalence Principle: validators must agree on the outcome category and the decisive evidence, not on identical wording. The accepted Builder work in this family, Prediction Resolver and Precedent Court, shares one trait: GenLayer judgment is central to the main workflow, not decoration around it. This console puts that judgment one click away.

```mermaid
flowchart LR
    A[Browser form<br/>claim + criteria + evidence URL] -->|genlayer-js writeContract| B[Precedent Court v2<br/>file_case, rule]
    B --> C[GenLayer validators<br/>fetch evidence, apply criteria]
    C -->|Equivalence Principle| D[Verdict + relation + reason<br/>stored on-chain]
    D -->|readContract get_case| E[Console shows verdict]
    F[Prediction Resolver<br/>get_market, payout_for] -->|readContract| G[Console shows outcome + payout]
```

## Contracts

### Precedent Court v2, Studio

Stare decisis for the agentic economy. Every ruling enters an on-chain precedent ledger, exact repeat filings reload earlier rulings from stored cases even after ledger eviction, and deviation must be named.

| Item | Value |
| --- | --- |
| Contract | `0x22B14A028099345223EF4c28a92bD72eE494D348` |
| Explorer | https://explorer-studio.genlayer.com/address/0x22B14A028099345223EF4c28a92bD72eE494D348 |
| Source | https://github.com/Bimobudimantoro/genlayer-precedent-court |

### Prediction Resolver, Studio Next

Question, resolution criteria, and source fixed before anyone takes a side. Validators fetch the source and resolve YES, NO, or UNRESOLVED, payout pro-rata with full refund if unresolved.

| Item | Value |
| --- | --- |
| Contract | `0xC3b1b2e71f257743574a1c53dDE5abb09476A525` |
| Explorer | https://explorer-studio-next.genlayer.com/address/0xC3b1b2e71f257743574a1c53dDE5abb09476A525 |
| Source | https://github.com/Bimobudimantoro/genlayer-prediction-resolver |

## Live test evidence, v3

Run 19 December 2026, the steward's intervening-filing scenario. Two ephemeral accounts filed back to back on Precedent Court v2: filing A finalized as case 15, then filing B from a different account finalized as case 16 and became the latest global case before A's selection ran (total 15 to 17). The exact selection function shipped in `index.html` was extracted and run against the live readback: it selected case 15 for filer A by the case ID returned by A's transaction, and also selected case 15 through the fail-closed exact-match fallback with the return value masked. Selecting the latest global case, the v2 behaviour, would have picked case 16, the other filer's case. A non-finalized receipt, zero exact matches, and two exact matches all abort selection with rule disabled. Honest scope: B was filed after A finalized and before A's selection read, which reproduces the steward's visible order; it does not claim timing control inside finalization itself.

| Step | Transaction | Result read back |
| --- | --- | --- |
| `file_case` A | [0xd865a28d...e0a022](https://explorer-studio.genlayer.com/tx/0xd865a28d2c3d962f9f6de95d9f8009086bb9587243f1b8cdf4bbfd8836e0a022) | finalized, `FINISHED_WITH_RETURN`, leader receipt return readable `15`, case 15 stored `OPEN` under filer A |
| `file_case` B (intervening, other account) | [0x8d595f78...0e621](https://explorer-studio.genlayer.com/tx/0x8d595f78652a01f9a06f03568a57aa8b170a3758d34c9f218b23ece97220e621) | finalized, return readable `16`, case 16 latest global, filer B |
| Selection for A with total 15 to 17 | read only | case 15 selected by tx return and by exact-match fallback, never case 16 |

## Live test evidence, v2

Run 18 December 2026 through the same `genlayer-js` 2.2.1 call path the page uses, ephemeral signer funded by `sim_fundAccount`, state read back after every transaction:

| Step | Transaction | Result |
| --- | --- | --- |
| `file_case` | [0xd3b6195f...458c](https://explorer-studio.genlayer.com/tx/0xd3b6195fa93913ada672bd1c0b81d86e9d67a4ea152abcf330044e805809458c) | finalized, total cases 14 to 15, case 14 stored `OPEN` |
| `rule(14)` | [0x52e1a041...3164d44](https://explorer-studio.genlayer.com/tx/0x52e1a041a7c5a9c47d9fe3dbaf3a6533b8c9b52e4299e4e098900e92f3164d44) | finalized, case 14 `RULED`, verdict `UPHELD`, relation `FOLLOW`, reason "Following Case 13: the evidence lists FOLLOW, DISTINGUISH, OVERRULE, and NO_PRECEDENT under Precedent relations." |
| `get_market(0)` | read only | `RESOLVED`, outcome `YES`, yes_total 100, no_total 0 |
| `payout_for(0, creator)` | read only | `100` |

## Run the console

Open the GitHub Pages deployment, or serve `index.html` from any static host. No build step. `genlayer-js` loads from the esm.sh CDN pinned at 2.2.1, and Studio RPC allows cross-origin calls.

## Honest scope

- The console does not custody funds and does not decide outcomes. Verdicts come from the deployed contracts and validator consensus.
- The ephemeral signer and `sim_fundAccount` funding are Studio development conveniences. Production would sign with the user's wallet.
- Prediction positions are accounting points for payout calculation, not transferred GEN.
- v1 was rejected because the page only displayed manual instructions. See [CHANGELOG.md](CHANGELOG.md).

## Roadmap

1. Wallet-connected signing as an alternative to the ephemeral Studio signer.
2. Agent Work Judge panel once its corrected contract is redeployed, same submit and read pattern.
3. Verdict history across both contracts with explorer links per ruling.
