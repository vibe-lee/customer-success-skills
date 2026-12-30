# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-30. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Turn this customer call note into a feature request for Product." | Yes | A product-ready problem brief without delivery promises. |
| "Capture the use case and impact behind this export request." | Yes | A product-ready problem brief without delivery promises. |
| "Triage churn risk for the whole account." | No | Handle the request directly or use a more relevant skill. |

## Safety example

A customer asks for an export button. Capture the reporting task and current workaround; do not tell them the feature is on next quarter's roadmap.

For a live run, record the client, date, observed activation, output artifact, and any correction.
