---
name: llm-integration-audit
description: Audit an app that calls an LLM API (identity, data sent, logs, prompt versioning, failure handling) and return prioritized findings with fixes. Use for reviews of AI integrations before production.
---

# LLM integration audit

Audit one application (or one repository) that calls an LLM API such as the Claude API. The audit follows five questions. For each one, read the real code and configuration, record what you found with file and line, and rate it. Never report a control as present unless you saw it in the code.

## When to use

- The user asks to review, audit, harden or "make production-ready" an AI integration.
- Before a first production release of a feature that calls an LLM.
- After an incident: wrong attribution, leaked data in logs, silent truncation, retired model.

Do not use it for prompt-writing help or for choosing a model.

## Step 1. Inventory

Find every place the application calls the LLM provider. Search for the SDK import, the API host, the key variable names and any HTTP client call to the provider.

Build one row per call site:

| Call site (file:line) | Purpose | Key source | Model ID | Prompt location | What is logged |
|---|---|---|---|---|---|

If several applications share a repository, treat each as its own row group. State how many call sites, keys, distinct model IDs and shared logs you found.

## Step 2. The five questions

### Q1. Who is calling?

- Is the provider key kept server-side only? Flag any key in client code, in the repository, in a config file under version control, or returned to the browser.
- Is the caller (user, customer, tenant, application) taken from the authenticated session or a verified token? Flag any identity read from a request parameter, a header or a hidden form field the client controls.
- Is there one key per application or per tenant, or one key shared by everything? A shared key cannot be revoked for one consumer.
- Is there a rotation procedure with an overlap period (new key live, old key kept briefly, then disabled)?
- Are per-tenant or per-user limits enforced before the provider call (requests per minute, monthly tokens, allowed models)?
- When a limit is hit, does the response say whether the limit is ours or the provider's, and whether waiting helps?

### Q2. What may be sent?

- Reconstruct one full request as actually sent: system prompt, user text, retrieved records, tool results. Inspect the assembled request, not only the user's text.
- List the sensitive value types it can carry (payment card numbers, emails, phone numbers, customer IDs, health data) and which part brought each one in.
- Is anything masked or removed before the call? Is the model's answer checked before it is shown or stored?
- Does the code send whole database rows when the model needs two fields? Recommend selecting only the needed columns.
- Pattern-based masking misses names and free text and can mask legitimate values. Say so when the only control is regular expressions.

### Q3. Where does it go and what do we keep?

- Which provider endpoint and region is used? Does any contract or customer require a location? Processing location, provider storage and our own copies are three separate answers.
- List every place our own systems keep request or response text: application logs, debug logs, HTTP or proxy logs, tracing spans, error reports, queues, caches, conversation tables, backups.
- For each copy: who can read it, how long it is kept, is it needed?
- Flag any log that can reconstruct the prompt. Recommend an event with identifiers and counts only: request ID, hashed caller, tenant, application, prompt version, model requested, model served, token counts, duration, stop reason, masking counts.

### Q4. Does it still behave?

- Where do prompts live? Flag prompts embedded in code with no version, owner or review date.
- Is the prompt version recorded with each request?
- Is there a set of real test cases with expected behavior (20 or more per assistant, including out-of-scope questions)? Is it run on every prompt change and every model change, and compared with a saved baseline?
- Are pass thresholds written down before the change is tested?
- Is the model ID pinned? Who receives provider retirement notices, and is there a dated plan to test the replacement?
- Can a change be released to a fixed subset of users and rolled back by configuration alone?

### Q5. What happens when it breaks?

- Is the stop reason read? Flag code that treats HTTP 200 as success without checking for truncation or refusal.
- Is structured output (JSON) validated before use, with a defined action when parsing fails?
- Is there a timeout on every provider call?
- Retries: which errors are retried, how many times, with what backoff? Flag retries on errors that cannot recover (invalid request, bad key, spend cap). A 429 with a retry-after value is waited on; a 429 without one is escalated after reading the error details.
- If there is a fallback model, is the fallback recorded and visible, or silent?
- Are truncation rate, refusal rate and fallback rate tracked separately from the error rate, each with a threshold, an action and a named owner?

## Step 3. Rate each finding

- **Critical**: exposed key, client-controlled identity, sensitive data written to logs, no timeout on a user-facing call.
- **High**: no per-tenant attribution, truncation or refusal treated as success, prompts unversioned in production, no test set.
- **Medium**: shared key, no rotation procedure, no staged rollout, retirement notices unowned.
- **Low**: missing metadata, thresholds without owners, documentation gaps.

## Step 4. Report

Lead with a three-line verdict: ready, ready with conditions, or not ready, and the single most important fix.

Then one table:

| # | Question | Finding | Evidence (file:line) | Severity | Fix |
|---|---|---|---|---|---|

Then a short section "Not verified": anything you could not check from the code (provider console settings, contracts, retention terms, infrastructure outside the repository). Say plainly that these were not checked.

Keep fixes concrete and sized to the application. For a single-team application, do not recommend building a central gateway; recommend the smallest change that closes the finding. Recommend a shared gateway only when several teams or applications need the same rule applied consistently.

Provider features and limits change. Before stating what the provider's platform does or does not offer (workspaces, spend limits, retention, regions, key management), check the current official documentation instead of relying on memory.

## PHP and MySQL specifics

When the application is PHP (including PHPRunner projects):

- Keys belong in server environment variables or a file outside the web root, never in JavaScript, never in a committed config file.
- Tenant or user identity comes from `$_SESSION` set at login, never from `$_GET`, `$_POST` or a custom header.
- Build the context sent to the model from explicit column lists, not `SELECT *`.
- Check cURL options: `CURLOPT_TIMEOUT` and `CURLOPT_CONNECTTIMEOUT` set, TLS verification left on.
- Check `error_log()`, custom log tables and any debug flag that writes request bodies.
- A usage table for events should index tenant, application and created date; store no prompt or answer text in it.
- Any SQL built from model output or user input must use prepared or escaped values.
