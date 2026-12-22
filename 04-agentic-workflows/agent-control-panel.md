# Agent Control Panel · Juno

> Module 4 · Decide When an Agent Acts on Its Own. Made with the Module 4 Lab Guide.

## Agent Plan

**Autonomy level:** 2 Semi-Autonomous (human-in-the-loop)

**Why this level:** The whole USP of Juno is it acts on it's own. It is expected to be semi-autonomous.

**Loop shape:** Planner-Executor

**Failure modes to watch:** Infinite Loops, Wrong Action, Silent Failures

## Control Panel

**Stop condition:** Stop after 3 attempts per ticket, adding more context on each retry, and 2 retries on a failed Jira create. If it still fails, the ticket goes to "Awaiting your inputs" with notes on what was tried.

**Tool output shape:** Every tool call (to read from Slack, Jira, Notion) returns either success or failure.  notify the PM and assignee.

**Confidence threshold:** Before a defect is logged, it must have no duplicate in Jira, all required fields filled in, a priority backed by evidence, and each impacted module supported by a log, commit or ticket reference.

**North Star:** Every issue must trace back to the internal Slack messages, Jira and Notion tickets and must have one of these - client, customer, business unit.

## Test Cases

### Infinite Loops

**Situation:** When notification service is down for maintenance Juno keeps trying the endpoint bringing down the available server memory

**What should happen:** Stop after 3 attempts

**Result:** It went as it should.

**PRD section to tighten:** 03 Loop: say what counts as an attempt for any tool call, add a per-call retry cap, backoff, timeout and memory limit, and give a fallback when notify is the tool that failed.

### Wrong Action

**Situation:** Juno correctly assigns the issue to Engineer & sends them a notification but after 10 tickets Juno keeps assigning the issue to Customer's contact directly

**What should happen:** Always ensure the assignment and notification only use PM, Engineering and IT staff and never back to external customer, Sales or Marketing organizations.

**Result:** It did not go as it should.

**PRD section to tighten:** 02 Tools: allow only the PM, Engineering and IT staff as assignees and notify recipients, and drop "defaults to". 05 Permissions: make external or Sales or Marketing assignees blocked. 06 Verification: check that the assignee is in the owner map.

### Silent Failures

**Situation:** When data is not found on a linked Feature, Juno simply finds the next story by the same customer and links it causing inflated impacted feature count. Discovered only after quarterly reconciliation with customer.

**What should happen:** If the customer story is not found, simply change the status to 'NEEDS CLARIFICATION' and assign to PM. DO NOT link unrelated stories.

**Result:** It did not go as it should.

**PRD section to tighten:** 02 Tools: add an explicit "not found" tool result and allow links only to IDs named in the source. 03 Loop: add "linked record not found" as an escalation trigger with status "NEEDS CLARIFICATION" assigned to the PM. 06 Verification: evidence must come from the original linked record, and counts must reconcile with the sources.
