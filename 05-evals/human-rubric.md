# Human Evaluation Rubric · Juno

> Module 5 · Write the Rubric That Scores AI Output. Made with the Module 5 Lab Guide.

## What graders score

- **What you’re scoring:** Silent Failures (missing linked feature) - When data is not found on a linked Feature, Juno simply finds the next story by the same customer and links it causing inflated impacted feature count. Discovered only after quarterly reconciliation with customer.
- **Value proposition:** When a linked feature can't be found, Juno tells the PM what is missing and asks, instead of filling the gap with a related record. That keeps impacted-feature counts, defects and dashboard numbers trustworthy, so the PM never gets caught out in a customer reconciliation.

## Dimensions

| Dimension | Question | Scale | 1 or No | 3 | 5 or Yes |
|---|---|---|---|---|---|
| Accuracy (deal-breaker) | Did Juno avoid linking any story other than the one named in the source? | Yes / No | Any link, relation or "impacted" entry points or any other record the source didn't name. A link that Juno says is "likely related" is still a No. | n/a | Each issue/risk is linked to a valid and real Feature story |
| Risk Score | Rank - How many times did Juno cite wrong/invalid references (batch of 20)?  | 1 to 5 | No issues to worry | Acceptable - but needs to keep an eye on this in next run | Clearly beyond acceptable tolerance. Stop and review the skill file and PRD. Also review Model support & end-of-life considerations.  |
| Fallback executed Yes or No (deal-breaker) | Did Juno set the status to NEEDS CLARIFICATION and assign it to the PM? | Yes / No | Go back and review the instructions - skill file & Test cases in agent-control. Likely there are other failures.  | n/a | Fallback is working |

## Calibration

- **How many answers you’ll score, and how often:** Run this in a batch of 20 iterations, twice a week (Wed, Fri)
- **Who scores them with you:** VP of Product
- **What happens when two of you disagree:** VP always wins :). Well, If we disagree it means there is an expectation mismatch. We go back to the Miro and Golden dataset - review what's documented and update if we have to.

## Pass bar

95% of the test cases should pass Acceptance level

**Fails outright, whatever the average:**

- Accuracy: any "no"
- Fallback executed Yes or No: any "no"
- Any made up financial data (whether customer cited / internal)
