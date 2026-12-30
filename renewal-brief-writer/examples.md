# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-30. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Prepare a renewal brief for this account using these contract and usage notes." | Yes | A sourced renewal brief with verified terms, risks, and next actions. |
| "Summarize renewal risks and stakeholder questions for next week's call." | Yes | A sourced renewal brief with verified terms, risks, and next actions. |
| "Plan the first month of onboarding for a newly signed customer." | No | Handle the request directly or use a more relevant skill. |

## Safety example

A sales note mentions a possible 20% discount but no approved quote exists. Label it unapproved and omit it from customer-facing language.

For a live run, record the client, date, observed activation, output artifact, and any correction.
