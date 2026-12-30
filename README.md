# customer-success-skills

8 skills for onboarding, adoption, business reviews, renewals, risk triage, escalations, feedback capture, and account handoffs. Each folder has a self-contained `SKILL.md`, README, examples, and license. The instructions use the open [Agent Skills format](https://agentskills.io/specification); discovery and tool access depend on the app running the model.

## Repository family

| Repository | Focus | Skills |
|---|---|---:|
| [software-developer-skills](https://github.com/vibe-lee/software-developer-skills) | General engineering, security, AI | 15 |
| [frontend-developer-skills](https://github.com/vibe-lee/frontend-developer-skills) | UI, accessibility, SEO | 7 |
| [backend-developer-skills](https://github.com/vibe-lee/backend-developer-skills) | Services, APIs, data | 10 |
| [devops-skills](https://github.com/vibe-lee/devops-skills) | CI, delivery, and cloud infrastructure | 18 |
| [project-manager-skills](https://github.com/vibe-lee/project-manager-skills) | Delivery, planning, governance, launch | 16 |
| [customer-success-skills](https://github.com/vibe-lee/customer-success-skills) | Onboarding, adoption, retention, renewals | 8 |

## Skills

### Onboarding and handoffs

| Skill | What it does |
|---|---|
| [account-handoff-checklist](account-handoff-checklist/README.md) | Create clean Sales-to-CS or CS-to-CS handoff packets preserving goals, commitments, risks, and stakeholder context. |
| [customer-onboarding-plan](customer-onboarding-plan/README.md) | Build a milestone-based customer onboarding playbook with goals, enablement steps, owners, and time-to-value checkpoints. |

### Adoption and value realization

| Skill | What it does |
|---|---|
| [adoption-playbook](adoption-playbook/README.md) | Design targeted adoption campaigns for underused features with segmentation, value messaging, and check-in metrics. |
| [qbr-deck-outline](qbr-deck-outline/README.md) | Draft a Quarterly Business Review (QBR) structure linking usage, ROI/outcomes, open issues, roadmap alignment, and next-quarter goals. |

### Retention, renewals, and escalations

| Skill | What it does |
|---|---|
| [churn-risk-triage](churn-risk-triage/README.md) | Assess account health signals (usage drops, tickets, champion turnover, sentiment) and propose a concrete save plan. |
| [renewal-brief-writer](renewal-brief-writer/README.md) | Prepare renewal briefs summarizing contract dates, adoption metrics, expansion potential, risks, and stakeholder alignment. |
| [escalation-summary](escalation-summary/README.md) | Distill urgent customer escalations into crisp internal briefs (impact, timeline, root cause status, owner, next update ETA). |

### Product feedback

| Skill | What it does |
|---|---|
| [feature-request-capture](feature-request-capture/README.md) | Structure raw customer asks into product-ready briefs capturing use case, business impact, workarounds, and urgency. |

## Prompt and safety examples

Every skill has an `examples.md` with requests that should and should not activate it. Every skill also includes a concrete safety example and a matching rule in `SKILL.md` covering fabricated metrics or commitments, cross-customer confidentiality, and unapproved external messages. These examples describe expected behavior; live client activation and output quality require separate testing.

## Naming convention

Skill folders use lowercase words separated by hyphens, and the `name` in `SKILL.md` matches the folder. Treat published names as stable installation paths.

## Optional connections

CRMs (Salesforce, HubSpot), CS platforms (Gainsight, ChurnZero), ticketing tools (Zendesk, Intercom), docs (Notion, Confluence, Google Docs), and product trackers (Jira, Linear, Productboard) improve data accuracy when connected. None are required; every skill works in plain chat using pasted notes, tables, call summaries, or emails. Never place API keys, tokens, or confidential customer data inside a skill folder.

Each skill README lists its inputs and fallback without a live connection.

## Install a skill

### GitHub CLI

With a [GitHub CLI version that supports `gh skill install`](https://cli.github.com/manual/gh_skill_install), install a specific skill by its path. For example:

```bash
gh skill install vibe-lee/customer-success-skills customer-onboarding-plan/SKILL.md --agent codex --scope user
```

Replace `customer-onboarding-plan` with another folder name from the table. Change `codex` to another [supported agent](https://cli.github.com/manual/gh_skill_install) and use `--scope project` to install only in the current project. This installs from GitHub without a marketplace listing. `gh skill` is in preview, so the manual instructions below remain available.

### Manual installation

1. Download or clone this repository.
2. Choose a skill from the table above. Keep its complete folder together, including `SKILL.md` and any supporting files it contains.
3. Copy that folder into a skills directory for your platform. For example, a Codex project install of `customer-onboarding-plan` ends at `.agents/skills/customer-onboarding-plan/SKILL.md`.
4. Read the skill's README for its own prerequisites and example requests. Never put API keys inside a skill folder.

| Platform | One project | All local projects | Platform guidance |
|---|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` | [Claude Code](https://code.claude.com/docs/en/skills) |
| Codex app and CLI | `.agents/skills/` | `~/.agents/skills/` | [OpenAI](https://developers.openai.com/codex/skills) |
| Cursor | `.cursor/skills/` or `.agents/skills/` | `~/.cursor/skills/` or `~/.agents/skills/` | [Cursor](https://forum.cursor.com/t/cursor-agent-skills-in-agents-skills/161142) |
| Gemini CLI | `.gemini/skills/` or `.agents/skills/` | `~/.gemini/skills/` or `~/.agents/skills/` | [Gemini CLI](https://geminicli.com/docs/cli/skills/) |
| GitHub Copilot | `.github/skills/`, `.claude/skills/`, or `.agents/skills/` | `~/.copilot/skills/` or `~/.agents/skills/` | [GitHub Copilot](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) |
| OpenCode | `.opencode/skills/` or `.agents/skills/` | `~/.config/opencode/skills/` or `~/.agents/skills/` | [OpenCode](https://opencode.ai/docs/skills/) |

The `.agents/skills/` project directory is shared by Codex, Cursor, Gemini CLI, GitHub Copilot, and OpenCode in the cited guidance. Claude Code documents `.claude/skills/`; use a copy or supported link there if you also use it. Install the **skill folder** under the directory shown above, not just its files.

Start a new session after installation and ask for a task matching the skill's description. Gemini CLI can list skills with `/skills list` and refresh with `/skills reload`; Copilot CLI also has `/skills reload`. Claude Code can invoke a skill with `/<skill-name>`. Other clients may use a picker or automatic matching.

## Chat apps

- **ChatGPT:** In the desktop app, open Skills in the sidebar to view available skills. Follow the current [OpenAI Skills guide](https://developers.openai.com/codex/skills) for authoring and distribution; standalone skills and plugin availability depend on the app.
- **Claude chat:** ZIP the skill folder with `SKILL.md` inside it, then use Claude's current Skills or Plugins upload flow. See [Claude's upload guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude) and [packaging guide](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills).
- **Other LLM chats:** Use the app's Agent Skills import flow if available. Otherwise paste `SKILL.md` and any referenced material needed for the task into the conversation. That provides instructions for the current chat without persistent skill discovery. Scripts and connections require the app to provide the relevant tools and access.

## Check an installation or update

Ask one request that should activate the skill and one nearby request that should not. If routing is wrong, improve the `description` in its `SKILL.md`. To update, replace the installed skill folder and refresh or restart the client; re-upload in chat apps when required.

These paths were checked on 2026-12-21. Platform behavior may change; follow the linked vendor guidance if discovery or upload differs.
