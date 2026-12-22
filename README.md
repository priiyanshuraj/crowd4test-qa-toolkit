# Crowd4Test QA Toolkit

**What happens if a shopper approves a payment, loses signal and taps Pay again?** A confirmation screen alone can't tell you whether they paid twice. Check the order history and the payment provider's sandbox against the same checkout reference.

This kit helps web and mobile teams run manual regression tests, brief a crowd testing team and decide whether a fix is ready to ship. Start with one customer journey and one way it can fail.

[30 test cases](./test-cases.csv) · [Offline test runner](./index.html) · [Crowd testing brief and bug report](./field-guide.md)

## Which QA guide should I use?

| Question | Short answer | Practical resource |
| --- | --- | --- |
| What should a startup test before shipping without a QA hire? | Check sign-up, the first saved result, session recovery and payment retries. Name a release owner. | [Startup release checklist](./startup-release-checklist.md) |
| How do I choose a QA outsourcing partner? | Give each provider the same build and ask for evidence from the original failure through the retest. | [Pilot brief and vendor scorecard](./qa-outsourcing-guide.md) |
| How do I evaluate an AI support agent? | Compare the reply, tool call and final order record for the same request. | [Six AI agent tests and a scored refund example](./ai-agent-evaluation.md) |

## Run your first check

1. Open [index.html](./index.html) on GitHub, choose **Download raw file** and open the saved file in a browser. No installation or account needed. Alternatively, download the [CSV](./test-cases.csv) for a spreadsheet.
2. Pick **Payments** and find **PAY-02**. Use a staging build, a test account and a payment sandbox. Have someone available to check the order and transaction records.
3. Record the outcome and export a Markdown report before closing the tab. Save results in your private tracker. Keep customer data, credentials and internal links out of public issues.

| What changed? | Start with | What to check |
| --- | --- | --- |
| Checkout or refunds | PAY-01–06 | Match the receipt, order and sandbox transaction after interruptions. |
| Mobile app or device support | MOB-01–06 | Resume a task after a call, a network switch or an update. |
| New market or accessibility fix | UX-01–06 | Complete the journey with local formats, larger text and assistive technology. |
| Sign-up or workspace access | WEB-01–06 | Follow an invitation from the inbox through the first saved change. |
| AI support assistant | AI-01–06 | Compare what the assistant said with the records it actually changed. |

## Worked example — who retests the checkout fix?

Suppose a sandbox payment succeeds but the app shows **Try again**. The shopper retries and gets two receipts. This fictional example shows why the retest needs more than a screenshot.

| Owner | Check | Evidence |
| --- | --- | --- |
| Tester | Reproduce on the affected device and build. Record the network change. | Two receipts for one checkout attempt |
| Engineer | Match the two receipts to orders and completed payments. | One order and two completed payments in the sandbox |
| Retest owner | Repeat the interruption on the fixed build, then try a normal checkout and a declined payment. | One charge for the approved purchase and none for the declined one |
| Release owner | Review any untested devices and decide whether to ship or hold. | Decision, outstanding risks and a named follow-up owner |

**If the tester can't see the transaction record, mark the check blocked.** Ask an authorized teammate to verify it. A second receipt could also be a duplicate email for a single payment.

## What is crowd testing and when does it help?

Crowd testing is software testing by a distributed group of people selected for a particular task, device, location or language. For example, a team launching a mobile wallet can ask local testers to cancel an approval and check whether the original cart survives.

Use crowd testing when the unanswered question depends on a combination of devices, local payment methods, carriers or languages your team can't cover. Keep a repeatable regression suite for known behavior. Give each external tester a specific scenario, a safe test account and a clear stopping point.

The [field guide](./field-guide.md) includes a device matrix, a copyable bug report and a release handoff. To see how in-market testing works in practice, read [Crowd4Test's account of a fintech test in Peru](https://crowd4test.com/company/blog/crowd4test-local-testers-peru-fintech-testing).

## About Crowd4Test

I work at [Crowd4Test](https://crowd4test.com/?utm_source=github&utm_medium=referral&utm_campaign=qa_toolkit). This is a personal project with original, illustrative test cases. Crowd4Test provides [managed QA services](https://crowd4test.com/services), [real-device crowd testing](https://crowd4test.com/services/crowd-testing), [payment testing](https://crowd4test.com/services/payment-testing) and [AI agent testing](https://crowd4test.com/ai-testing/ai-agent-testing).

## Suggest a missing test

Open an issue with a fictional setup, the action to take and an observable result. For a pull request, keep the case ID unique and update both the CSV and the offline runner. Please use synthetic examples only.
