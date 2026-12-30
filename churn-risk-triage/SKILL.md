---
name: churn-risk-triage
description: Assess a customer account's retention risk and propose a response plan. Use when usage, sentiment, support, stakeholder, or renewal signals suggest an account may churn.
---

# churn-risk-triage

Identify a plausible risk mechanism and a near-term action the team can verify.

## Inputs

Usage trend, support history, relationship notes, contract and renewal timing, stakeholder changes, customer goals, and known alternatives.

## Workflow

1. Confirm the account, time window, and evidence behind each risk signal.
2. Separate data quality issues and seasonal behavior from a genuine decline.
3. Identify the likely causes and who can confirm them with the customer.
4. Prioritize a small set of actions with owner, timing, and success signal.
5. Return a risk assessment with uncertainty and a follow-up date.

## Decision checks

- Do not label a customer as leaving based on a single metric.
- Avoid promising discounts, roadmap changes, or executive support without approval.
- Keep sensitive account details within authorized channels.

## Safety rule

A dashboard shows usage down 30% during the customer's annual shutdown. Investigate seasonality before marking the account high risk.

## Output and connections

Return signals, confidence, likely drivers, next actions, owner, and review date. CRM, support, and product analytics are optional; pasted account records work in chat. Do not contact the customer unless asked.
