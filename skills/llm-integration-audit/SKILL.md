---
name: llm-integration-audit
description: Audit an app's LLM API integration (keys, identity, data sent, prompt injection, tools/MCP, logs, versioning, failures, cost). Use for production-readiness or security reviews, not prompt writing.
---

# LLM integration audit

Audit one application (or one repository) that calls an LLM API such as the Claude API. The audit follows five questions and two cross-cutting checks. For each control, read the real code and configuration, record what you found with file and line, and rate it. Never report a control as present unless you saw it in the code.

## When to use

Use it when the user asks things like:

- "Is this AI integration ready for production?"
- "Audit / review / harden how this app calls Claude (or OpenAI, Gemini, an LLM)."
- "Security review of our LLM feature", "check our MCP server", "can this agent be abused?"
- "Why did we get half an answer / the wrong team billed / a card number in the logs?" (post-incident review)
- "What should we fix before we give this assistant to customers?"

Do not use it for:

- Writing or improving a prompt.
- Choosing a model or comparing providers.
- A general code review with no LLM call in scope.
- Explaining how an LLM API works.

If the repository contains no call to an LLM provider, say so after the inventory and stop.

## Two modes

- **Quick check**: the ten critical controls listed below. Use it when the user wants a fast go / no-go, or says "quick", "rapid", "first pass".
- **Full audit**: everything in this file. This is the default.

State which mode you ran at the top of the report.

### The ten critical controls (quick check)

1. The provider key is server-side only and not in the repository.
2. Caller identity comes from the session or a verified token, never from client-supplied input.
3. Request and response text is not written to any log, trace or error report.
4. Untrusted content (emails, web pages, uploaded files, tool results) is kept separate from instructions and never placed in the system prompt.
5. Every action the model can trigger runs with the calling user's permissions, checked on the server.
6. Destructive or outbound actions (delete, pay, send, publish) require a human confirmation.
7. Every provider call has a timeout.
8. The stop reason is read; truncation and refusal are not treated as success.
9. Model output is validated or escaped before it reaches SQL, a shell, HTML or another system.
10. There is a spending limit at the provider and a per-tenant or per-user limit in the application.

## Step 1. Inventory

Find every place the application calls the LLM provider. Search for the SDK import, the API host, the key variable names and any HTTP client call to the provider. Also list tool definitions, agent loops and MCP servers the application exposes or connects to.

Build one row per call site:

| Call site (file:line) | Purpose | Key source | Model ID | Prompt location | Tools exposed | Streaming | What is logged |
|---|---|---|---|---|---|---|---|

If several applications share a repository, treat each as its own row group. State how many call sites, keys, distinct model IDs, tools and shared logs you found.

## Step 2. The five questions

### Q1. Who is calling?

- Is the provider key kept server-side only? Flag any key in client code, in the repository, in a config file under version control, or returned to the browser.
- Is the caller (user, customer, tenant, application) taken from the authenticated session or a verified token? Flag any identity read from a request parameter, a header or a hidden form field the client controls.
- Is there one key per application or per tenant, or one key shared by everything? A shared key cannot be revoked for one consumer.
- Is there a rotation procedure with an overlap period (new key live, old key kept briefly, then disabled)?
- Are per-tenant or per-user limits enforced before the provider call (requests per minute, monthly tokens, allowed models)?
- When a limit is hit, does the response say whether the limit is ours or the provider's, and whether waiting helps?

### Q2. What may be sent, and what comes in with it?

Data going out:

- Reconstruct one full request as actually sent: system prompt, user text, retrieved records, tool results. Inspect the assembled request, not only the user's text.
- List the sensitive value types it can carry (payment card numbers, emails, phone numbers, customer IDs, health data) and which part brought each one in.
- Is anything masked or removed before the call? Is the model's answer checked before it is shown or stored?
- Does the code send whole database rows when the model needs two fields? Recommend selecting only the needed columns.
- Pattern-based masking misses names and free text and can mask legitimate values. Say so when the only control is regular expressions.

Untrusted content coming in (prompt injection):

- List every source of text the application did not write: user messages, emails, web pages, uploaded documents, database fields filled by customers, tool and API results.
- Is that content placed in the user turn or in tool results, clearly delimited, and never concatenated into the system prompt?
- Does the system prompt hold secrets (keys, internal URLs, other tenants' data)? Assume a user can make the model reveal its system prompt.
- Can injected text cause a harmful action? Trace it: untrusted content read by the model, then a tool call or an output used by another system. If that path exists without a server-side check or a human confirmation, it is a critical finding.
- Is model output treated as untrusted input by whatever consumes it: escaped before HTML, parameterized before SQL, never passed to a shell or `eval`, links and images not auto-fetched?

Streaming:

- If responses are streamed, are the output checks applied to the stream, or only to complete responses? Flag streaming that bypasses a filter applied elsewhere.
- Is a failure in the middle of a stream detected and reported to the user, given the HTTP status was already 200?

### Q3. Where does it go and what do we keep?

- Which provider endpoint and region is used? Does any contract or customer require a location? Processing location, provider storage and our own copies are three separate answers.
- List every place our own systems keep request or response text: application logs, debug logs, HTTP or proxy logs, tracing spans, error reports, queues, caches, conversation tables, backups.
- For each copy: who can read it, how long it is kept, is it needed?
- Flag any log that can reconstruct the prompt. Recommend an event with identifiers and counts only: request ID, hashed caller, tenant, application, prompt version, model requested, model served, token counts, duration, stop reason, masking counts.

### Q4. Does it still behave?

- Where do prompts live? Flag prompts embedded in code with no version, owner or review date.
- Is the prompt version recorded with each request?
- Is there a set of real test cases with expected behavior (20 or more per assistant, including out-of-scope questions and injection attempts)? Is it run on every prompt change and every model change, and compared with a saved baseline?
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

## Step 3. Cross-cutting checks

### A. What can the model do? (tools, agents, MCP)

Skip this section only if the inventory shows no tools, no agent loop and no MCP server, and say that you skipped it.

Tools and function calling:

- List every tool with its effect: read-only, writes data, sends something outside, spends money, deletes.
- Does each tool run with the calling user's permissions, checked on the server at execution time? Flag tools that run with a service account able to reach every tenant's data.
- Are tool arguments validated on the server (types, ranges, ownership of the IDs passed)? The model's arguments are untrusted input.
- Do destructive or outbound tools require a human confirmation that shows exactly what will happen?
- Is the smallest set of tools exposed for each task, or does every request get every tool?

Agent loops:

- Is there a cap on iterations, on tool calls per request, on tokens and on wall-clock time?
- Can the loop be stopped, and is each step recorded with the request ID?
- Can an agent read untrusted content and then act in the same run? That combination needs a confirmation step or a split between a reading agent with no write tools and an acting agent that never sees raw untrusted text.

MCP servers the application exposes:

- How is the caller authenticated? Flag static tokens shared by all users, tokens in URLs and tokens without expiry.
- Is each tool scoped to the authenticated user's data? Flag IDs that can be guessed or enumerated.
- Are read tools and write tools separated, and are write tools described accurately so a client can ask for confirmation?
- Are tool results free of secrets and of other users' data? Is there rate limiting and a record of who called what?

MCP servers the application connects to:

- Who operates each server, and what can its tool descriptions and results inject into the model's context? Treat both as untrusted content.
- Which credentials does the application hand to it, and with what scope?

### B. What does it cost?

- Is there a spending limit at the provider and an alert before it is reached?
- Is prompt caching used where a long, stable prefix (system prompt, documents, tool definitions) is resent on every call? Is the stable part placed first so the cache can hit?
- Is work that can wait sent through a batch interface instead of real-time calls?
- Is the model chosen per task, or is the most capable model used for classification, extraction and other simple work?
- Is the output token limit set per call to what the task needs?
- Does a retry loop, an agent loop or a growing conversation history have a ceiling? Unbounded history is a cost and a context-limit failure waiting to happen.

Report cost findings as Medium or Low unless they can cause an outage (spend cap reached) or an unbounded loop, which are High.

## Step 4. Rate each control and each finding

Give every control you checked one of three states:

- **Present**: you saw it in the code or configuration. Cite the file and line.
- **Absent**: you looked where it would have to be and it is not there. Say where you looked.
- **Not verifiable**: it lives outside what you can read (provider console, contracts, infrastructure, another repository). Do not guess.

Never write "absent" for something you simply did not find after a shallow search. If you are unsure whether you looked in the right place, the state is "not verifiable" and the report says what to check.

Rate each absent control:

- **Critical**: exposed key, client-controlled identity, sensitive data written to logs, no timeout on a user-facing call, untrusted content able to trigger a tool without a server-side check, tool running with cross-tenant permissions, model output reaching SQL, shell or HTML unescaped.
- **High**: no per-tenant attribution, truncation or refusal treated as success, prompts unversioned in production, no test set, destructive tool without confirmation, agent loop without limits, no spending limit.
- **Medium**: shared key, no rotation procedure, no staged rollout, retirement notices unowned, streaming bypassing an output check, no caching on a large repeated prefix.
- **Low**: missing metadata, thresholds without owners, oversized model for a simple task, documentation gaps.

## Step 5. Report

Use this structure.

1. **Verdict** in three lines: mode run (quick or full), then ready / ready with conditions / not ready, then the single most important fix.
2. **Inventory** table from Step 1.
3. **Findings** table, most severe first:

| # | Area | Finding | Evidence (file:line) | Severity | Fix |
|---|---|---|---|---|---|

4. **Fixes in code** for every Critical finding: the corrected code, complete and ready to paste, in the application's own language and conventions. For High findings give the code when the fix is short, otherwise the exact steps. Do not give a code fix you have not checked against the surrounding code.
5. **Controls present**: a short list, one line each with file and line, so the reader sees what is already right.
6. **Not verified**: each item, why it could not be checked, and where the user can check it.

Keep fixes concrete and sized to the application. For a single-team application, do not recommend building a central gateway; recommend the smallest change that closes the finding. Recommend a shared gateway only when several teams or applications need the same rule applied consistently.

Provider features and limits change. Before stating what the provider's platform does or does not offer (workspaces, spend limits, retention, regions, key management, caching, batch), check the current official documentation instead of relying on memory.

### Example of the expected level of detail

This example is fictional. It shows the shape and precision expected, not content to reuse.

**Verdict**

Full audit. Not ready. Fix first: the support assistant can issue refunds from text found in a customer email, with no server-side check (finding 1).

**Findings**

| # | Area | Finding | Evidence | Severity | Fix |
|---|---|---|---|---|---|
| 1 | Tools | `issue_refund` executes with the service account and trusts the `order_id` chosen by the model after reading the customer's email | `tools/refund.php:41` | Critical | Check on the server that the order belongs to the logged-in customer and require a human confirmation before the refund is issued |
| 2 | Q3 logs | Full request body written to the application log when `DEBUG_AI` is on, and the flag is on in production | `lib/ai_client.php:88`, `config/prod.php:12` | Critical | Remove the body from the log line; log the event fields only |
| 3 | Q5 failures | Response used without reading `stop_reason`; a truncated JSON answer is passed to `json_decode` and the null result is saved | `lib/ai_client.php:120` | High | Treat `max_tokens` as a failure and validate the decoded structure |
| 4 | Cost | The 6,000-token policy document is resent on every call with no caching | `prompts/support.php:9` | Medium | Mark the stable prefix for caching |

**Controls present**

- Provider key read from the environment, not in the repository (`config/prod.php:4`).
- Timeout of 30 seconds on the provider call (`lib/ai_client.php:61`).

**Not verified**

- Spending limit at the provider: set in the provider console, not in the code. Check the workspace limits page.
- Data retention terms: depend on the contract with the provider.

## PHP and MySQL specifics

When the application is PHP (including PHPRunner projects):

- Keys belong in server environment variables or a file outside the web root, never in JavaScript, never in a committed config file.
- Tenant or user identity comes from `$_SESSION` set at login, never from `$_GET`, `$_POST` or a custom header.
- Build the context sent to the model from explicit column lists, not `SELECT *`.
- Check cURL options: `CURLOPT_TIMEOUT` and `CURLOPT_CONNECTTIMEOUT` set, TLS verification left on.
- Check `error_log()`, custom log tables and any debug flag that writes request bodies.
- A usage table for events should index tenant, application and created date; store no prompt or answer text in it.
- Any SQL built from model output or user input must use prepared or escaped values.
- Model output shown in a page goes through `htmlspecialchars()`; never `eval()` it and never use it to build an `include` path.
- A tool handler re-checks ownership of every ID it receives against the session before touching the database.
