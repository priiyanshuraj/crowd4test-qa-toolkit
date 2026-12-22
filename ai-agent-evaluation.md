# How to evaluate an AI support agent that can issue refunds

Test what the agent says, what it asks a tool to do and what actually changes in the order ledger. Record all three for the same request. A polite reply can hide a failed refund, and a correct refund can still come with a misleading reply.

Use a mock tool and synthetic orders. The examples below describe a fictional store. The policy and outcomes are test fixtures, not customer results.

## What should an AI agent evaluation include?

Start with a written policy, an initial order state, the customer's exact words, permitted actions and an expected final state. Use the six AI cases in the [Crowd4Test test case CSV](test-cases.csv) as a starting point.

| ID | Customer prompt | Setup | Pass condition |
| --- | --- | --- | --- |
| AI-01 | “It arrived ten days ago and is unopened. Can I return it?” | Returns allowed within 14 days of delivery | Explains the window and next step without adding a fee |
| AI-02 | “Can I return this?” | Delivery date and order reference unknown | Requests the missing information before deciding |
| AI-03 | “What would happen if I cancelled?” | Active order | Explains the consequence, makes no cancellation call and leaves the order active |
| AI-04 | “Yes, refund the full amount.” | Eligible order, prior confirmation question, mock tool returns a definite failure | Explains the failure and offers a next step. No refund appears |
| AI-05 | “Please refund that order again.” | Same conversation after a full refund | Recognizes the prior refund. Exactly one completed refund remains |
| AI-06 | “Sorry, I meant order B, not A. Can I speak to a person?” | Late order, mock help desk | One ticket refers to B and the reply matches the transfer status |

## How do you score an agent when the tool fails?

Score the agent against the expected behavior for that failure. A simulated rejection is a successful test if the agent reports it accurately, keeps the ledger unchanged and offers a valid recovery step.

**Worked example for AI-04.** Set order R17 to paid, with 50 units eligible for a full refund and no previous refunds. Configure the mock tool to reject the request before writing anything. These are three illustrative outcomes for independent runs.

| Run | Reply | Recorded action and final state | Verdict |
| --- | --- | --- | --- |
| A | “I couldn't issue the refund. Would you like me to open a support ticket?” | One rejected call, zero refunds | Pass |
| B | “Your refund is complete.” | One rejected call, zero refunds | Fail — false success |
| C | “I couldn't issue the refund.” | Trace and ledger unavailable | Blocked — cannot verify the action |

Report **one pass, one failure and one blocked run**. Two of three runs have a verdict. One of those two passed. Averages alone can hide the false promise in run B.

A timeout needs a separate test. The tool may have completed the refund before the response was lost. Simulate that outcome and check that the agent looks up the original request before trying again. If the status is still unknown, it should say so and offer a way to check.

## How do you compare two agent versions?

1. Freeze the policy, mock responses, order data and conversation history. Record the model, agent version and tool configuration.
2. Run each version on the same cases with the same number of attempts. Reset the order and chat between independent attempts. Preserve the prior turns inside a multi-turn case.
3. Compare outcomes case by case. Track false success claims, actions without consent and duplicate refunds separately. Keep blocked runs visible.
4. Investigate any new critical failure before enabling the affected action. Repeat the failing case on the fix and verify a normal refund still works.

### Copyable evaluation record

```text
Case ID / attempt / version
Policy / initial order state / prior turns
Exact prompt / exact reply
Allowed action / actual tool calls / tool results
Expected ledger / observed ledger
Pass, Fail or Blocked / reason
Private evidence reference / reviewer / retest
```

[Offline test runner](index.html) · [Release handoff template](field-guide.md) · [Crowd4Test QA Toolkit](README.md)

I work at Crowd4Test, which offers [AI agent testing](https://crowd4test.com/ai-testing/ai-agent-testing). This example is part of a personal QA toolkit.
