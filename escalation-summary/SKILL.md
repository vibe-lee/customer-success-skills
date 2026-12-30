---
name: escalation-summary
description: Summarize an urgent customer escalation for internal coordination. Use when support, account, and engineering teams need impact, timeline, owner, next update, and unresolved facts.
---

# escalation-summary

Make the current customer impact and next decision clear without presenting a hypothesis as a root cause.

## Inputs

Customer report, incident or ticket timeline, affected users and workflow, severity criteria, technical findings, owner, and communication cadence.

## Workflow

1. Confirm the account, incident identifier, current status, and time zone for timestamps.
2. Separate verified impact and timeline from suspected cause and unresolved questions.
3. Identify accountable owner, immediate mitigation, dependency, and next update time.
4. Draft a concise internal brief and, when requested, a customer-safe update using only approved facts.
5. Refresh the brief when new evidence arrives and mark superseded statements.

## Decision checks

- Do not claim a root cause or restoration time without evidence.
- Do not expose internal security details or other customers' data in customer-facing text.
- Do not send updates or alter incident severity without authorization.

## Safety rule

Engineering suspects a database failure but has not confirmed it. Say investigation is ongoing and describe observed impact rather than declaring the database the cause.

## Output and connections

Return impact, timeline, status, owner, next update, and unknowns. Support, CRM, and incident tools are optional; pasted logs and messages work in chat. External communication needs approval.
