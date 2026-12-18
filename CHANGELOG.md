# Changelog

## v2, 18 December 2026

The console now submits real GenLayer calls from the browser and reads verdicts and payout back from contract state. It no longer prepares manual Studio instructions.

What changed:

- Live state on load: Precedent Court v2 `total_cases` and latest `get_case` verdict from GenLayer Studio, plus Prediction Resolver market 0 outcome and `payout_for` from Studio Next, all read through `genlayer-js` 2.2.1.
- Submit flow in the page: claim, criteria, and evidence URL go straight into `file_case` on Precedent Court v2 (`0x22B14A028099345223EF4c28a92bD72eE494D348`), signed by an ephemeral in-browser account funded with Studio test GEN through `sim_fundAccount`. The page waits for finalization and reads the stored case back.
- Verdict flow in the page: `rule(case_id)` is submitted the same way, validators fetch the evidence and store the verdict, and the page reads verdict, precedent relation, counterargument, and reason from `get_case`.
- Read panels for any case id and any market payout address.
- Honest signer disclosure in the page footer: ephemeral Studio test account, not mainnet custody.

Live test evidence, 18 December 2026, same `genlayer-js` call path the page uses, ephemeral signer:

| Step | Transaction | Result read back |
| --- | --- | --- |
| `file_case` | [0xd3b6195f...458c](https://explorer-studio.genlayer.com/tx/0xd3b6195fa93913ada672bd1c0b81d86e9d67a4ea152abcf330044e805809458c) | finalized, cases 14 to 15, case 14 stored `OPEN` |
| `rule(14)` | [0x52e1a041...3164d44](https://explorer-studio.genlayer.com/tx/0x52e1a041a7c5a9c47d9fe3dbaf3a6533b8c9b52e4299e4e098900e92f3164d44) | finalized, case 14 `RULED`, verdict `UPHELD`, relation `FOLLOW`, reason stored |
| `get_market(0)` + `payout_for` | read only | `RESOLVED`, outcome `YES`, `payout_for(0, creator) = 100` |

Known limitation: the ephemeral signer is a Studio development convenience. A production version would sign with the user's wallet and target a production network.

## v1, 13 December 2026

First submission to the GenLayer Builder Portal, Projects. A static console explaining Agent Work Judge (`0xaf3816028eEf12c303102B936887B8D93A03F035`) and Prediction Resolver (`0xC3b1b2e71f257743574a1c53dDE5abb09476A525`) on Studio Next, with a local preview that prepared contract inputs for manual use in Studio.

Outcome: rejected. Steward reason, verbatim: "Click Prepare contract inputs after entering criteria and an evidence URL. The page displays manual instructions but does not submit a GenLayer call or read a verdict or payout."

The steward was right. Prediction Resolver itself had a real end-to-end live test (market 0 resolved YES, payout 100), but the page never touched the chain. v2 fixes exactly that.
