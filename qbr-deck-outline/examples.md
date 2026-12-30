# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-30. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Outline a QBR for this account using its goals and usage data." | Yes | A business review outline with evidence, gaps, and next-quarter decisions. |
| "Create an executive business review agenda from these notes." | Yes | A business review outline with evidence, gaps, and next-quarter decisions. |
| "Triage an urgent customer outage escalation." | No | Handle the request directly or use a more relevant skill. |

## Safety example

A draft slide says the customer saved $500,000, but only login data exists. Replace it with verified adoption facts and mark value as unmeasured.

For a live run, record the client, date, observed activation, output artifact, and any correction.
