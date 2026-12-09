# Changelog

## 1.1.0 - 2026-12-09

- New checks: prompt injection from untrusted content, streaming, tools and function calling, agent loops, MCP servers (exposed and consumed), cost.
- Quick check mode with ten critical controls, next to the full audit.
- Three states per control: present, absent, not verifiable.
- Report now includes corrected code for critical findings, the controls already in place, and a worked example.
- Clearer trigger description, with phrases that should and should not start the audit.
- Not yet tested on a real repository.

## 1.0.0 - 2026-12-09

- First version of the skill.
- Five-question audit: caller identity, data sent, routing and retention, behavior under change, failure handling.
- Severity scale and report format.
- PHP and MySQL specific checks.
