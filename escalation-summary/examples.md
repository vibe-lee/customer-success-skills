# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-30. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Turn this escalation thread into an internal incident brief." | Yes | A concise escalation brief with verified impact, owner, and next update. |
| "Summarize customer impact and next update from these support notes." | Yes | A concise escalation brief with verified impact, owner, and next update. |
| "Write a long-term feature request from customer feedback." | No | Handle the request directly or use a more relevant skill. |

## Safety example

Engineering suspects a database failure but has not confirmed it. Say investigation is ongoing and describe observed impact rather than declaring the database the cause.

For a live run, record the client, date, observed activation, output artifact, and any correction.
