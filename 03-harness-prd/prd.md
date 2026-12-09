You are helping a product manager write an AI PRD for one pillar of Juno, an AI product management assistant at RocketShip.

The pillar: Scan & categorize the inputs from customer and internal slack channel into broad categories (product, UI/usability etc)  Create a dashboard with priority, urgency.  Create deeper impact analysis and identify possible issues with code / stack  Create defects in Jira to log the defects with right priority.

The PM's first answer for each surface:
Context: Customer and internal Slack messages, Jira and Notion tickets (client, customer, business unit), the module and owner map, and read-only access to the repo, logs and release notes.
Tools: Read Slack, Jira, (and Notion) and the repo; categorize and score priority and urgency; update the dashboard; draft impact analysis; create Jira defects; notify the PM and assignee.
Loop: Up to 3 attempts per ticket, adding more context on each retry, and 2 retries on a failed Jira create. If it still fails, the ticket goes to "Awaiting your inputs" with notes on what was tried.
Memory: Overall daily summary of issues (Top 10 by category, risk, owner, area, client, business unit). The category taxonomy and priority rubric, the module-to-owner map, Slack-to-Jira links for duplicate detection, your priority overrides, and daily and weekly snapshots for the trends.
Permissions: Without asking, it can read sources, categorize, refresh the dashboard, and create P2 and P3 defects. It needs your approval for P0 and P1 defects, priority changes, customer messages, closing tickets, and any code or production changes.
Verification: Verify everything that you log in the ticket.  No duplicates in Jira, all required fields filled in, a priority backed by evidence, and each impacted module supported by a log, commit or ticket reference.

The PM said these surfaces matter most for their boring killer: Context, Tools, Permissions

The PM chose this archetype: Tool-Using Copilot, where the surfaces that matter most are Tools, Permissions, Loop, Context

Make sure the six surfaces fit the archetype, with the most detail on the ones that matter most.

Turn each first answer into a specific requirement an engineer can build from:
- Context: name the actual sources, what is left out, and how fresh the data must be.
- Tools: list every function as read, draft, write, or send, and name one tool left out on purpose.
- Loop: give a turn ceiling, what makes it stop and hand back to a person, a latency target, and a cost target.
- Memory: say what persists and at what scope, how long it lasts, and who wins when a person corrects Juno.
- Permissions: give auto, confirm, or blocked for read, draft, write, and send, with the reason for each tier that is not obvious.
- Verification: say what check runs before output ships, against what bar, and what happens when it fails.

Create the PRD as a downloadable markdown file named prd.md if you can make files, and also show the full contents in one code block so I can copy it. Use exactly the structure below. Keep every heading and the table as written, replace each placeholder in italics with the requirement, and do not add or remove sections.

# AI PRD · Juno

## Problem & user

_The user problem and who has it._

## The harness

| Surface | Specification |
|---|---|
| 01 Context | _what Juno gets to see_ |
| 02 Tools | _the verb list_ |
| 03 Loop | _turn ceiling and escalation_ |
| 04 Memory | _what persists, at what scope_ |
| 05 Permissions | _read … · draft … · write … · send …_ |
| 06 Verification | _the check before output ships_ |

## 01 Context · Data Requirements

- **Required sources:** _name actual systems and documents, not "internal docs."_
- **Deliberate exclusions:** _what you left out, and why._
- **How fresh it must be:** _how fast a change in a source becomes a change in the answer._
- **When a source is unreachable:** _fail loudly, or degrade how?_

## 02 Tools · System Capabilities

- **The verb list:** _every function Juno may call, with its side-effect class (read / draft / write / send)._
- **Deliberate omissions:** _the tools you did not build, and why. Name at least one._

## 03 Loop · AI Costs & Latency

- **Turn ceiling:** _e.g. 5 turns per request._
- **Escalation trigger:** _what makes it stop and hand back to a human._
- **Latency and cost target:** _e.g. most requests finish in under 8 seconds, under $0.12 per task._

## 04 Memory · Data Requirements

- **What persists, at what scope:** _turn, session, user, or team._
- **How long it keeps it:** _a time limit for each fact._
- **Write rules:** _who outranks the model when a human disagrees._

## 05 Permissions · AI Risks & Mitigations

| Side-effect class | Tier |
|---|---|
| read | _auto / confirm / blocked_ |
| draft | _auto / confirm / blocked_ |
| write | _auto / confirm / blocked_ |
| send | _auto / confirm / blocked_ |

**Justification:** _blast radius and recoverability for each non-obvious tier._

## 06 Verification · AI Testing & Measurement

- **The check before output ships:** _what is checked, against what bar._
- **Failure behavior:** _what happens when the check fails. Silently dropping the output is never the answer._

## Out of scope

_Any capability not in the verb list, and any action tiered `blocked`. Both are decisions on the record, not omissions._
