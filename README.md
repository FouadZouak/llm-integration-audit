# llm-integration-audit

A Claude skill that audits an application calling an LLM API and returns prioritized findings with concrete fixes.

It answers one practical question before a release: **is this AI integration ready for production?**

## What it checks

The audit follows five questions and two cross-cutting checks. Each control is checked against the real code and configuration, with file and line as evidence.

| # | Area | Examples of what is checked |
|---|---|---|
| 1 | Who is calling? | Key kept server-side, identity taken from the session or a verified token, one key per tenant, rotation, per-tenant limits |
| 2 | What may be sent, and what comes in with it? | The assembled request, sensitive values, masking, prompt injection from untrusted content, streaming |
| 3 | Where does it go and what do we keep? | Processing region, provider storage, our own copies in logs, traces, queues and caches |
| 4 | Does it still behave? | Prompt versioning and ownership, test set with a baseline, pinned model, staged rollout and rollback |
| 5 | What happens when it breaks? | Stop reason handling, JSON validation, timeouts, retry rules, visible fallback, thresholds with owners |
| A | What can the model do? | Tool permissions, argument validation, human confirmation, agent loop limits, MCP servers exposed or used |
| B | What does it cost? | Spending limits, prompt caching, batch, model choice per task, unbounded loops and history |

It also includes checks specific to PHP and MySQL applications (including PHPRunner projects).

## Two modes

- **Quick check**: ten critical controls, for a fast go / no-go.
- **Full audit**: everything above. This is the default.

## What you get

1. A three-line verdict: mode run, then ready / ready with conditions / not ready, then the most important fix.
2. An inventory of every call site: purpose, key source, model ID, prompt location, tools exposed, streaming, what is logged.
3. A findings table with evidence, severity (critical, high, medium, low) and a fix for each finding.
4. Corrected code, ready to paste, for every critical finding.
5. The controls already in place, with file and line.
6. A "Not verified" section listing what could not be checked from the code and where to check it.

Every control is reported as present, absent or not verifiable, so "not found" is never confused with "missing".

Fixes are sized to the application. The skill does not recommend building a central gateway for a single-team application.

## Install

**Claude Code**

Copy the skill folder into your skills directory:

```bash
git clone https://github.com/FouadZouak/llm-integration-audit.git
cp -r llm-integration-audit/skills/llm-integration-audit ~/.claude/skills/
```

For one project only, copy it to `.claude/skills/` inside that project instead.

**Claude apps**

Zip the `skills/llm-integration-audit` folder and upload it as a skill in your Claude settings.

## Use

Ask Claude in plain words, for example:

- "Audit the LLM integration in this repository."
- "Is our Claude integration ready for production?"
- "Review how this app calls the API after last week's incident."
- "Quick check: can this agent be abused through the emails it reads?"
- "Security review of our MCP server."

## Repository layout

```
skills/
  llm-integration-audit/
    SKILL.md      The skill instructions
README.md
CHANGELOG.md
LICENSE
```

## Limits

- The audit reads code and configuration. It cannot see provider console settings, contracts, retention terms or infrastructure outside the repository, and it says so in the report.
- Provider features and limits change. The skill instructs Claude to check current official documentation before stating what a provider's platform offers.
- The findings support a review. They are not a compliance certification.

## Background

The five questions come from an enterprise architecture approach for LLM deployments: one request path, and five things it must be able to answer. The checklist here is written for small and mid-sized applications where a full gateway would be oversized.

## License

MIT. See [LICENSE](LICENSE).
