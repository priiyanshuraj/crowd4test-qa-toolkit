# Release testing checklist for startups without a QA hire

Before shipping, check that a new customer can get in, finish the first useful task and recover from an interruption. If the product takes payments, reconcile a successful purchase and a retry against the payment sandbox. Assign a person to verify each outcome and one person to make the release decision.

This checklist uses a fictional subscription app with an invitation flow and a draft editor. Replace the draft with the first result your customer expects, such as a booked appointment or a sent invoice.

## What should a small team test first?

Start with the journey most affected by this release. Keep one normal path and one recovery path. Use the IDs below in the [test case spreadsheet](test-cases.csv) or [offline runner](index.html). Work in staging with synthetic accounts and a sandbox payment method.

| Check | Suggested owner | Action | Evidence of success |
| --- | --- | --- | --- |
| Sign-up · WEB-01 | Founder | Accept a viewer invite in a signed-out browser | Correct workspace and viewer role |
| Onboarding · WEB-04 | Product lead | Save a named draft and reopen it in another tab | Exactly one draft with the original text |
| Recovery · WEB-06 | Engineer | Let the session expire during editing and try to save | Accurate save status and a clear recovery path or loss warning |
| Purchase · PAY-01 | Engineer | Pay once and reload the receipt | One order and one successful payment at the displayed price |
| Retry · PAY-02 | Engineer and tester | Lose the connection after approval and return to checkout | One completed payment for the checkout, verified in the sandbox |
| Decline · PAY-03 | Tester | Try a declined method, then a working one | The cart survives and only the successful attempt creates a paid order |

One person can cover several roles. Record the build, device, owner and actual outcome for each row. Keep the evidence in a private tracker.

## What changes the checklist?

- **An app update** — Save a draft on the previous version and install the candidate over it (MOB-05). A fresh installation skips this risk.
- **A new country** — Compare local prices and dates across checkout and the receipt (UX-01 and UX-02). For a local wallet, add a tester who can use the required device and approved test setup in that market.
- **A redesigned form** — Complete it with a keyboard, then trigger and correct an error with a screen reader (UX-05 and UX-06). These are spot checks only.
- **An AI support agent** — Force the mock refund tool to fail (AI-04). Compare the reply with the tool result and refund ledger. A claim of success fails the check even if the reply sounds helpful.

## Which bugs should block a release?

Hold the affected flow if a customer could be charged twice, lose saved work without warning or enter the wrong workspace. If a critical result cannot be verified, record it as **Blocked** and get the missing evidence before enabling that flow.

### Worked example — the draft that vanished

A tester sees “Saved” after the session expires. The draft is gone after signing back in. Record WEB-06 as **Fail**. Keep the previous build available and hold the editor change.

On the fixed build, repeat the expiry with a fresh draft. Verify the status message, sign back in, recover the text and save again. Repeat WEB-04 with an active session. A corrected message alone would leave the draft recovery question open.

## Who signs off when there is no QA lead?

Name the founder or engineering lead who can delay the release or disable the affected feature. Ask a teammate to verify the fix on the original setup. Copy this note into the release thread.

> **Build and change** — ___  
> **Checks passed / failed / blocked / not run** — ___  
> **Customer impact and untested setups** — ___  
> **Fix, retest build and evidence** — ___  
> **Ship or hold, owner and time** — ___  
> **Rollback trigger and person on call** — ___

[Get the full bug report template](field-guide.md) · [Compare QA outsourcing options](qa-outsourcing-guide.md) · [Crowd4Test QA Toolkit](README.md)
