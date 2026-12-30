# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-30. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Turn these signed deal notes into a CS handoff packet." | Yes | A sourced account handoff packet with confirmed commitments and open questions. |
| "Prepare a handoff checklist for the new account manager." | Yes | A sourced account handoff packet with confirmed commitments and open questions. |
| "Build the customer's 60-day onboarding schedule." | No | Handle the request directly or use a more relevant skill. |

## Safety example

Sales notes mention a possible custom feature but the signed scope does not. Record it as an unconfirmed discussion, not a delivery commitment.

For a live run, record the client, date, observed activation, output artifact, and any correction.
