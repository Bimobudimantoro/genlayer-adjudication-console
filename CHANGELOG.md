# Changelog

## v3, 19 December 2026

v2 was rejected on review 19 December 2026. Steward reason, verbatim: "Another filing becomes visible after this browser's filing and before its post-finalization count read. The browser selects the other case, can rule it if still open, and displays its verdict as the result of the user's filing. Verify filing success and use the case ID returned by that transaction, not the latest global ID."

The steward was right: v2 set the filed case from the post-finalization `total_cases` count. v3 removes that selection entirely.

What changed:

- Receipt verification first: the page requires a finalized lifecycle and a finished-with-return execution on the `file_case` receipt before selecting anything. A missing, non-finalized, or errored receipt aborts with rule disabled.
- Case identity from the transaction: when the receipt exposes the return value (verified Studio shape, leader receipt result payload readable as the case ID), the page uses that ID, checks it sits inside the new-case window, and verifies the stored case matches this filer, claim (300-char contract cut), criteria (1000-char contract cut), and evidence URL exactly before enabling rule.
- Fail-closed fallback: if the return value is not exposed in a readable form, the page scans only cases created since filing began and requires exactly one exact match on filer, claim, criteria, and evidence. Zero or multiple matches abort selection, rule stays disabled, nothing is guessed.
- The page-load latest-case panel is now labelled as the latest case on-chain, whoever filed it, not the user's filing.
- The `rule` receipt is verified the same way before the verdict is read back.

Live test, 19 December 2026, steward scenario: filing A from one ephemeral account finalized as case 15 (tx `0xd865a28d2c3d962f9f6de95d9f8009086bb9587243f1b8cdf4bbfd8836e0a022`, return readable `15`), then filing B from a different account finalized as case 16 (tx `0x8d595f78652a01f9a06f03568a57aa8b170a3758d34c9f218b23ece97220e621`, return readable `16`) and became the latest global case, total 15 to 17, before A's selection ran. The selection function extracted verbatim from the shipped `index.html` selected case 15 for A by tx return, and case 15 again through the exact-match fallback with the return masked. The v2 latest-global selection would have picked case 16. Non-finalized receipt, zero matches, and two matches all abort. Honest scope: B landed after A finalized and before A's selection read, the steward's visible order; no claim of timing control inside finalization. Neither intervening case was ruled.

Known limitation: unchanged from v2, the ephemeral signer is a Studio development convenience, not mainnet custody.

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
