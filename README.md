# GenLayer Adjudication Console

![GenLayer Adjudication Console architecture](architecture.svg)

**Judgment from public evidence, committed on-chain.**

An open-source web console for two deployed GenLayer Intelligent Contracts that make the decisions normal smart contracts cannot:

| Decision | Contract | Possible outcomes |
| --- | --- | --- |
| Did an agent complete the work to the written acceptance criteria? | **Agent Work Judge** | `APPROVED` / `REJECTED` / `NEEDS_REVIEW` |
| Did the predicted event happen, according to the agreed public source? | **Prediction Resolver** | `YES` / `NO` / `UNRESOLVED` |

Every outcome is stored on-chain with a one-sentence reason from validator consensus.

## Why GenLayer

Deterministic contracts are excellent at arithmetic and poor at judgment. Bounty payout, freelance escrow, grant milestones, agent reputation, and prediction markets all depend on reading evidence and applying natural-language rules.

GenLayer is the adjudication layer for the agentic economy. Intelligent Contracts run in GenVM, fetch public web evidence, let AI validators apply the written criteria, and reach consensus under the Equivalence Principle: validators must agree on the outcome category and the decisive evidence, not on identical wording.

```mermaid
flowchart LR
    A[Fix the rules<br/>criteria + source URL] --> C[GenLayer validators]
    B[Submit public evidence<br/>README, repo, report] --> C
    C -->|gl.nondet.web.render<br/>LLM applies criteria| D{Equivalence Principle}
    D --> E[Agent Work Judge<br/>APPROVED / REJECTED / NEEDS_REVIEW]
    D --> F[Prediction Resolver<br/>YES / NO / UNRESOLVED]
    E --> G[Verdict + reason on-chain]
    F --> G
```

## The two contracts

### Agent Work Judge

For bounty payout, escrow release, milestone tranches, and agent-to-agent disputes.

| Item | Value |
| --- | --- |
| Contract | `0xaf3816028eEf12c303102B936887B8D93A03F035` |
| Explorer | https://explorer-studio-next.genlayer.com/address/0xaf3816028eEf12c303102B936887B8D93A03F035 |
| Source | https://github.com/Bimobudimantoro/genlayer-agent-work-judge |

```text
create_task(title, criteria)          open a task with written acceptance criteria
submit_evidence(task_id, evidence)    attach public HTTPS evidence
judge(task_id)                        validators fetch evidence and judge it
get_task(task_id)                     read verdict, reason, and status
```

### Prediction Resolver

For prediction markets with no centralized resolver and no external oracle. The question, resolution criteria, and source are fixed before anyone takes a side, so nobody can move the goalposts after seeing the result.

| Item | Value |
| --- | --- |
| Contract | `0xC3b1b2e71f257743574a1c53dDE5abb09476A525` |
| Explorer | https://explorer-studio-next.genlayer.com/address/0xC3b1b2e71f257743574a1c53dDE5abb09476A525 |
| Source | https://github.com/Bimobudimantoro/genlayer-prediction-resolver |

```text
create_market(question, criteria, source_url)   fix the rules first
place_position(market_id, side, amount)        YES or NO points by caller
resolve(market_id)                             validators read the source, once
get_market(market_id)                          outcome, reason, totals
payout_for(market_id, address)                 pro-rata payout or full refund
```

## Live test evidence

Prediction Resolver was tested end to end on GenLayer Studio Next on 13 December 2026. The market asked whether its own README describes YES, NO, and UNRESOLVED outcomes, with the raw README as the agreed source.

| Step | Transaction | Result |
| --- | --- | --- |
| Deploy | [0xda80e7a4...f521bb5](https://explorer-studio-next.genlayer.com/tx/0xda80e7a4ad23754c1bee047282778a6f9b906ce9ebfba7e340956b4b2f521bb5) | FINALIZED, SUCCESS |
| create_market | [0x369da9a6...b5fec583](https://explorer-studio-next.genlayer.com/tx/0x369da9a6344d5d4da5bec094a6b59adbc4d2c985cb2d7c581894d950b5fec583) | market 0 created |
| place_position | [0x0fe8d0d3...843bfe](https://explorer-studio-next.genlayer.com/tx/0x0fe8d0d357f7620504cf364992fa8c958d144cca7093503d23cf6c95ed843bfe) | YES, 100 points |
| resolve | [0x4618d280...4d9800](https://explorer-studio-next.genlayer.com/tx/0x4618d280d79054b58a472895e75d02e66a90ee517132baf4de6e3405344d9800) | outcome **YES** with validator reason |

After resolution, `get_market(0)` returned status `RESOLVED`, outcome `YES`, yes_total 100, no_total 0, and `payout_for(0, creator)` returned **100**.

## Run the console

Open `index.html` in any browser, or visit the GitHub Pages deployment. No build step, no dependencies. The console explains both contracts, links to explorer evidence, and prepares the exact contract inputs for Studio.

## Honest scope

- This console does **not** custody funds and does **not** decide outcomes.
- The binding verdict always comes from the deployed Intelligent Contract and GenLayer validator consensus.
- Prediction positions are accounting points for payout calculation, not transferred GEN, so there is no stuck-funds risk in this version.
- Contracts are deployed on Studio Next, GenLayer's development network.

## Roadmap

1. Wallet-connected calls from the console instead of copy-paste inputs.
2. Escrow wiring so an APPROVED verdict releases payment automatically.
3. Market creation templates for common sources: GitHub releases, official announcements, sports results.
4. Verdict history page reading past judgments from both contracts.
