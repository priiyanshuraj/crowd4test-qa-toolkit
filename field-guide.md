# How to run a crowd testing cycle

[Toolkit home](./README.md) · [Test cases](./test-cases.csv) · [Offline runner](./index.html)

Start with the question your team cannot answer in the lab. For example, can a shopper get back to a paid order after switching from a wallet app to a browser on a weak mobile connection?

## 1. Copy this test brief into a private tracker

| Field | Example for a sandbox checkout |
| --- | --- |
| Decision | Can we enable the new wallet return flow for Android users? |
| Scope | PAY-01, PAY-02 and PAY-04 on the candidate build |
| Out of scope | Production, real money, personal wallets and unrelated account settings |
| Access | Coordinator distributes separate test accounts through the approved private channel. Use one synthetic order per attempt. |
| Setup | Install the agreed build. Confirm that the app and wallet both show the test environment. |
| Stop rule | Stop if asked for real funds or personal documents, if another user's information appears or if the environment is unclear. Notify the coordinator privately. |
| Timing | State the window and time zone. Reserve a second slot with the same testers after the fix. |
| Evidence | Record case ID, build, device, OS, browser, connection, local time with offset and a redacted order alias. |
| Owners | Name a coordinator, an engineer who can check the sandbox, a retester and a release decision maker. |

## 2. Choose devices and markets

Use the last release's device mix, support reports and a list of changed features. Pick a common configuration as a baseline, a known problem configuration and a new or underserved one. Replace the illustrative assignments below with combinations your product supports.

| Assignment | Device and environment | Task | Why it matters |
| --- | --- | --- | --- |
| A | Common Android phone, Chrome, Wi-Fi | PAY-01 and PAY-04 | Establish successful and cancelled behavior. |
| B | Same model, OS and browser, local mobile data | PAY-02 | Compare recovery with the Wi-Fi baseline. Repeat PAY-02 on Wi-Fi to isolate the network effect. |
| C | Oldest supported Android version, default browser, local wallet sandbox | PAY-02 and PAY-04 | Check return navigation on an older environment. |
| D | Small-screen device, supported local language, large text | UX-01 and UX-04 | Check whether the total and final action remain readable. |

A language setting cannot establish whether a local carrier or wallet works. Ask an in-market tester to verify the actual setup. Record unavailable combinations as coverage gaps.

## 3. Report a defect someone else can reproduce

Copy this block into a **private** issue. Remove names, addresses, tokens, payment details and personal notifications from evidence.

```text
Title  [Case ID] Observable failure after specific action
Build / environment / device / OS / browser
Market / language / connection / time with offset
Setup and synthetic data alias
Steps
1.
2.
3.
Expected result
Observed result
Reproduced __ times in __ attempts
Customer impact and available workaround
Redacted evidence and private issue reference
Fix owner / retest owner / next check time
Retest build / same setup result / related checks / remaining gaps
```

**Example title** — [PAY-02] Returning from wallet approval shows Pay again for an already paid order.

Keep the observed symptom separate from its suspected cause. Two receipts, two orders and two settled charges require different fixes. Link duplicate reports under one issue and preserve the device list.

## 4. Retest and hand off

- [ ] Reproduce on the original build when safe. Record the outcome and number of attempts.
- [ ] Repeat on the fixed build with a fresh test order and the same setup.
- [ ] Try one nearby success path and one cancellation or decline.
- [ ] Ask the engineer to reconcile the order with sandbox records. A missing record check leaves the case blocked.
- [ ] Record gaps, including devices that were unavailable for retest. Keep the original failure attached.

| Result | Meaning |
| --- | --- |
| Pass | The expected result was observed and the necessary evidence was checked. |
| Fail | An observed result contradicted the expectation. |
| Blocked | A prerequisite or a way to verify the outcome was missing. |
| Not run | Nobody attempted this case in this configuration. |

### Release note to copy

```text
Build and scope
Passed / failed / blocked / not run
Unresolved customer impact and affected configurations
Fixes retested with evidence
Coverage gaps and who will close them
Recommendation and reason
Ship / hold decision, owner and timestamp
Rollback trigger and owner
```

A confirmed duplicate charge warrants a hold on the affected flow until fixed and retested. If the team can isolate the feature, document how it will stay disabled and who will verify that control. The internal release owner makes the final decision.

## 5. Adapt the same process for AI support

For AI-01 through AI-06, use a test policy, mock tools and a synthetic order ledger. Record the policy version, model version, exact input, reply and resulting action for each run. Start a fresh conversation for each independent attempt. Keep the prior turn for a follow-up test such as AI-05.

Compare the outcome against the expected facts and actions. If the assistant promises a refund but the mock ledger shows none, record a failure even when the wording sounds reassuring. Report how many times the outcome occurred across attempts.

[More about Crowd4Test's crowd testing services](https://crowd4test.com/services/crowd-testing?utm_source=github&utm_medium=referral&utm_campaign=qa_toolkit)
