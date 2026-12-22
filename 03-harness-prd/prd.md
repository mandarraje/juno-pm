# AI PRD · Juno

## Problem & user

RocketShip sells a B2B end-to-end data platform. Customer issues reach the product team through customer and internal Slack channels, Jira and Notion. The product manager reads these by hand, sorts them into categories, guesses priority and urgency, works out which modules and code are affected, and logs defects in Jira. Urgent issues get buried, the same issue is logged twice, and defect priority is inconsistent. The user is the product manager who owns daily triage. Engineers and IT staff who own the affected modules are secondary users who receive notifications. This pillar is a Tool-Using Copilot at autonomy level 2 (semi-autonomous, human in the loop) with a planner-executor loop. Juno scans and categorizes inputs, keeps a dashboard of priority and urgency, writes an impact analysis that flags possible code and stack issues, and logs Jira defects at the right priority. It has no approval authority. It asks the PM before any high-impact action and marks anything unclear NEEDS CLARIFICATION instead of guessing.

## The harness

| Surface | Specification |
|---|---|
| 01 Context | Allowlisted customer and internal Slack channels, Jira and Notion tickets (client, customer, business unit), the module-to-owner map, and read-only repo, logs and release notes. Every claim cites a Jira key, Slack link or Notion ID. |
| 02 Tools | Read: Slack, Jira, Notion, repo, logs, releases, memory. Draft: categorize, score, impact analysis, defect. Write: dashboard, Jira defect, link, priority change, close, queue move, memory. Send: notify PM, Engineering and IT only. Every tool returns success, not_found or failure. |
| 03 Loop | 3 attempts per ticket and 3 tries per tool call (2 retries), with timeouts and a memory cap. Then hand the ticket to the PM in "Awaiting your inputs", or mark it NEEDS CLARIFICATION when a linked record is not found. |
| 04 Memory | Team scope: taxonomy, rubric, owner map, Slack-to-Jira links, daily and weekly snapshots. PM scope: priority overrides and clarification answers. The PM always outranks Juno. |
| 05 Permissions | read auto · draft auto for internal drafts, blocked for external communications · write auto for dashboard and P2/P3 defects, confirm for P0/P1, priority changes and closing, blocked for code, production and external assignees · send auto to PM, Engineering and IT, blocked for everyone else. |
| 06 Verification | No duplicate, all required fields, priority backed by evidence, every impacted module backed by a log, commit or ticket from the original linked record that names it, assignee in the owner map, counts that reconcile with sources. |

## 01 Context · Data Requirements

- **Required sources:**
  - Slack: customer-facing channels and internal triage channels on a PM-maintained allowlist of channel IDs, including thread replies.
  - Jira: the support and defect projects (key, summary, details, reported priority, status, assignee, client name and ID, customer name and ID, business unit).
  - Notion: the customer issues database, with the same fields.
  - The module-to-owner map (module, owning team, default assignee).
  - Repo, read-only: files for the affected module paths, plus commits and pull requests from the last 90 days.
  - Logs and error monitoring, read-only: the last 7 days, scoped to the module and client in question.
  - Release notes and deploy history: the last 30 days.
  - Every issue Juno works on must trace back to a Slack message, Jira ticket or Notion ticket and carry at least one of client, customer or business unit. Anything else is not processed. Every claim in Juno's output cites the Jira key, Slack message link or Notion document ID it came from.
- **Deliberate exclusions:** Direct messages and private channels not on the allowlist. Contracts, legal documents and ARR or pricing data, because contract, legal and regulator questions go to the PM. Personal and health data (PII and PHI), which is redacted before analysis, so Juno sees customer names and IDs only. Secrets and environment files in the repo. Raw log payloads (Juno sees error signatures, counts and timestamps only). HR, finance and email systems. None of these are needed for triage, and each widens the blast radius of a mistake.
- **How fresh it must be:** A new or edited Slack, Jira or Notion item shows up on the dashboard within 15 minutes. Repo, logs and release notes are read live when an impact analysis runs. The module-to-owner map is re-read at the start of each run and cached for at most 24 hours. The daily summary is ready by 8:00 AM in the PM's time zone.
- **When a source is unreachable:** Fail loudly. The dashboard shows a banner naming the source and the time of the last successful read. Tickets that depend on it move to "Awaiting your inputs" with the reason. Juno never fills a gap from memory or from content older than the freshness limits. If only the repo or logs are down, Juno still categorizes and scores, marks the impact analysis "unverified", and creates no defect, because verification cannot pass. A record that is missing from a reachable source is not an outage. It returns `not_found` and follows the rules in 02 Tools.

## 02 Tools · System Capabilities

- **The verb list:**
  - read: `slack.read` (allowlisted channels and threads), `jira.search`, `jira.get`, `notion.query`, `repo.read` (files, commits, pull requests), `logs.query`, `releases.read`, `memory.read`.
  - draft (internal only): `categorize` (assigns a category from the taxonomy: product, UI/usability, performance, data and integrations, security, other), `score` (priority P0 to P3 and urgency, citing a rubric rule and evidence), `analyze_impact` (impacted modules and possible code or stack issues, each with a reference), `defect.draft` (the full Jira payload, with the assignee taken only from the module-to-owner map).
  - write: `dashboard.refresh`, `jira.create_defect`, `jira.link` (links a ticket only to a record whose ID is named in the source thread or ticket), `jira.update_priority`, `jira.close_ticket`, `queue.move` (moves a ticket to "Awaiting your inputs" with notes, or sets status NEEDS CLARIFICATION and assigns the PM), `memory.write` (links, summaries, snapshots).
  - send: `notify` (messages the PM and the ticket's assignee only, and only if that person is on the Engineering or IT staff list or is the PM).
  - Every tool call returns one of three results: `success`, `not_found` (the call worked but the record does not exist) or `failure` (the call did not complete). `not_found` is never treated as success and never as a reason to look for a substitute.
- **Deliberate omissions:**
  - No code-change, pull request or deploy tool. Juno describes a suspected code or stack problem as text and never edits code or touches production.
  - No tool that sends or drafts customer-facing or other external communication. Those requests are routed to the PM.
  - No Jira bulk-edit or delete tool, because a mistake would be hard to find and undo.
  - No tool that reads direct messages, private channels, contracts or legal documents.
  - No tool that searches for "similar" records to fill a missing link. A link is made only to an ID the source names.

## 03 Loop · AI Costs & Latency

- **Turn ceiling:** 3 attempts per ticket. An attempt is one pass of categorize, score, analyze and verify. Each retry adds context in this order: more thread history, related tickets for the same client and module, then logs and recent commits. Every tool call also has its own cap: 3 tries (the first call plus 2 retries) with waits of 2 seconds and 10 seconds between them, and a 30-second timeout per call. A call that fails all 3 tries counts as one failed attempt on the ticket. Juno runs one retry at a time, never in parallel, and per-ticket working memory is capped at 256 MB. Hitting the cap stops the run and hands the ticket to the PM. A failed `jira.create_defect` gets the same 2 retries.
- **Escalation trigger:** Juno stops and hands the ticket to the PM in these cases:
  - Verification still fails after attempt 3.
  - `jira.create_defect` still fails after 2 retries.
  - A P0 or P1 defect is ready for approval.
  - A required source is unreachable.
  - The evidence conflicts, or the source thread is ambiguous.
  - A linked record returns `not_found`. Juno links nothing, sets the status to NEEDS CLARIFICATION, assigns the PM, and says in the note which ID was not found and where it was cited.
  - An assignee or recipient would fall outside the PM, Engineering and IT staff.
  - A request involves contracts, legal matters or a regulator.
  
  The ticket moves to "Awaiting your inputs" with notes on what was tried, which check failed and what Juno needs from the PM. If `notify` itself fails all 3 tries, Juno stops calling it. The ticket shows "notification not delivered" on the dashboard and in the queue, and only the PM can trigger a resend.
- **Latency and cost target:** A new ticket is categorized, scored and on the dashboard within 2 minutes (p90). The full impact analysis and defect draft finish within 5 minutes (p90). Cost target is under $0.40 per ticket including retries, with a hard stop at $1.00 per ticket that hands the ticket to the PM.

## 04 Memory · Data Requirements

- **What persists, at what scope:**
  - Team scope: the category taxonomy and priority rubric, the module-to-owner map, Slack-to-Jira links for duplicate detection, the overall daily summary of issues (top 10 by category, risk, owner, area, client and business unit), and daily and weekly snapshots for trends.
  - PM scope: priority overrides, the PM's comments, and the PM's answers to NEEDS CLARIFICATION questions (stored as the confirmed link).
  - Turn and session scope: working context for a ticket (thread text, log excerpts) is discarded when the run ends. Juno stores IDs and permalinks, not message text, and never stores PII or PHI.
- **How long it keeps it:** Taxonomy, rubric and owner map until the PM changes them (versioned). Slack-to-Jira links for 12 months, or 90 days after the Jira ticket closes if that is earlier. Daily summaries for 90 days. Weekly snapshots for 2 years. Priority overrides, comments and clarification answers for 12 months after the ticket closes.
- **Write rules:** The PM outranks Juno whenever they disagree. A priority override applies immediately and Juno never reverses it. Juno may raise the question again only with new evidence, and only by asking. Only the PM edits the taxonomy, rubric and owner map. Juno may write only links, summaries and snapshots, and a link is written only for an ID named in a source or confirmed by the PM. Every correction is logged with who made it and when.

## 05 Permissions · AI Risks & Mitigations

| Side-effect class | Tier |
|---|---|
| read | auto, on allowlisted sources only |
| draft | auto for internal drafts (impact analysis, defects, requirements) · blocked for external customer communications |
| write | auto for dashboard refresh, memory writes, queue moves, links to IDs named in the source and P2/P3 defects · confirm for P0/P1 defects, any priority change and closing a ticket · blocked for code and production changes, and for assigning anyone outside the PM, Engineering and IT staff |
| send | auto for notifications to the PM, Engineering and IT staff only · blocked for customers, Sales, Marketing and every other external or non-technical recipient |

**Justification:**
- **write, P2/P3 defects and housekeeping (auto):** A wrong defect is a low-cost Jira entry the PM can fix or close in one click, and the dashboard and memory writes are internal and reversible.
- **write, P0/P1 defects, priority changes, closing (confirm):** P0 and P1 defects trigger pages and executive attention that cannot be undone once people react. A priority change overrides the PM's own judgment. A wrongly closed ticket drops off the dashboard and is hard to notice.
- **write, external assignees (blocked):** An assignment to a customer contact exposes internal triage to an outside party and cannot be taken back once they see it. The owner map is the only source of assignees.
- **write, code and production (blocked):** Juno has read-only repo access and no tool for this. Juno proposes a fix as text and a human makes the change.
- **send, notifications (auto):** Named internal recipients only, and a low cost if one is redundant.
- **send, external (blocked):** The recipient is external, the message cannot be unsent, and it can make commitments on RocketShip's behalf. The PM asked for approval, but the skill file says Juno never sends or drafts external communication, so these requests go to the PM.
- **draft (auto internal, blocked external):** Internal drafts leave nothing behind until the PM acts on them. Drafts for customers are the PM's job.

## 06 Verification · AI Testing & Measurement

- **The check before output ships:** Before a defect is logged or a link is made, all six checks must pass.
  1. No duplicate: a Jira search on client, module and summary, plus the Slack-to-Jira link table, finds no open match.
  2. Required fields: client name and ID, customer name and ID, business unit, category, summary, details, priority, module, assignee and source link are present, with at least one of client, customer or business unit and a source link back to Slack, Jira or Notion.
  3. Priority evidence: the priority cites a rubric rule and at least one evidence item (customers affected, error counts from logs, contract or revenue risk reported in the ticket, reported priority).
  4. Impact evidence: every impacted module has at least one log line, commit or ticket that names that module and comes from the original linked record, never from a substitute.
  5. Assignee and recipients: the assignee is in the module-to-owner map, and every assignee and notify recipient is the PM or on the Engineering or IT staff list.
  6. Reconciliation: the impacted-module count equals the number of modules with evidence, every link points to an ID named in the source, and every claim cites a Jira key, Slack link or Notion ID.
- **Failure behavior:** A failed check triggers the next attempt, which fetches the missing evidence. If it still fails after attempt 3, no defect is created and no link is made. The ticket moves to "Awaiting your inputs" with the failed checks, what was tried and what is needed, and the PM is notified. A missing linked record sets NEEDS CLARIFICATION and assigns the PM straight away. Failed tickets stay visible on the dashboard with a count, and nothing is dropped silently. Each week the PM reviews 20 random tickets. The targets are at least 90% category agreement, at least 90% of priorities within one level of the PM's, and zero duplicate defects. Two results are deal-breakers: any substitute or unrelated link, and any assignment or notification outside the PM, Engineering and IT staff. One of either stops the rollout until it is fixed.

## Out of scope

Code changes, pull requests and deploys. Any customer-facing or other external communication, drafted or sent. Jira bulk edits and deletes. Reading direct messages, private channels, contracts and legal documents. Email. Searching for substitute records to fill a missing link. Any code or production change, any external assignee, and any external or non-technical notification recipient, all of which are tiered `blocked`. Both the missing tools and the blocked actions are decisions on the record, not omissions.
