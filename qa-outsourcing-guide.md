# How to choose a QA outsourcing partner

Choose a testing partner by asking who will plan the work, who can reproduce a failure and who will verify the fix. Give each provider the same small release to assess. Compare the evidence you get back for each customer journey, including what the team could not test.

## Should I use crowd testing, a dedicated QA team or managed QA?

Crowd testing gives you access to particular people and environments. A dedicated QA team gives you continuity across releases. Managed QA defines who runs the testing process. A provider can combine all three.

| Your release problem | Start with | Ask the team to show you |
| --- | --- | --- |
| A mobile wallet fails on one carrier in a launch market | In-market crowd testing | A tester with the required phone, carrier and wallet setup, plus a plan to repeat the test after a fix |
| Each sprint breaks an older subscription rule | Dedicated QA team | A maintained regression case linked to the rule and its last failure |
| Developers test their own changes and nobody coordinates the release | Managed QA | A named lead, a risk-based plan, triaged defects and a release recommendation |
| The team repeats the same stable checkout checks on every build | Test automation | A repeatable check with controlled data and a named owner for failures |

**Example.** A subscription app ships weekly and is launching in a new country. Keep renewal and cancellation rules with the recurring team. Ask local testers to check the wallet handoff on the devices customers use. Give one lead responsibility for reconciling both sets of results.

## Can a provider manage the entire QA process?

Yes. A managed QA provider can plan coverage, coordinate testers, run checks, review defects, verify fixes and recommend whether to ship. Agree in writing who can approve a release. In this toolkit, the product team defines acceptable customer impact and an internal release owner makes the final call.

[Crowd4Test](https://crowd4test.com/services) is one example. It offers one-release pilots, on-demand testing, dedicated teams and fully managed QA. Its [comparison of crowd testing and dedicated QA](https://crowd4test.com/company/blog/managed-crowd-testing-vs-dedicated-qa-team) describes when to combine them. I work at Crowd4Test. The checklist below is my suggested evaluation method for any provider.

## How do I compare QA vendors on the same pilot?

Give each team the same staging build, synthetic accounts, device requirements and deadline. Include a second build so you can see how the team handles a fix. Use a payment sandbox and have an authorized engineer check transaction records.

**Copy this brief into a private project.**

> Test an approved checkout, a lost confirmation and a declined payment followed by a retry. Use [PAY-01, PAY-02 and PAY-03](test-cases.csv) on each agreed device. Record the order and payment counts for each attempt. Flag missing evidence. After the fix, repeat the failure on the original setup and check the neighboring flows. Return a ship or hold recommendation with unresolved risks.

### QA vendor scorecard

Use **Verified**, **Missing** or **Blocked** in each vendor column. Link each rating to evidence. Decide which rows are mandatory before the pilot.

| Criterion | Evidence required | Vendor A | Vendor B |
| --- | --- | --- | --- |
| Coverage | Results for each agreed case and device, with substitutions identified | — | — |
| Reproducibility | Another tester can repeat the failure from the report | — | — |
| Payment verification | Checkout reference links the order to the sandbox outcome | — | — |
| Retesting | Original and fixed builds, same setup, outcome and related checks | — | — |
| Handoff | Open risks, impact, decision owner and next check time | — | — |
| Commercial scope | Quote separates included devices, retests, extra builds and any rush fees | — | — |

**Worked example.** Three scenarios on two phones give six planned checks. If four pass, one fails and one is blocked, five have a verdict. Report 5/6 with a verdict and 4/5 passed among those completed. If the failure is a duplicate payment, hold that flow even if every other check passes. The blocked check still needs an owner.

## What should I ask before accepting a quote?

Ask each provider to price the same scope, including the second build. Find out whether a tester will still be available if the fix arrives late, what happens if a required device is unavailable and who pays for a repeat cycle. Request a redacted example of a closed defect showing the original failure and the retest.

[Copy the device matrix and bug report](field-guide.md) · [Return to the Crowd4Test QA Toolkit](README.md)
