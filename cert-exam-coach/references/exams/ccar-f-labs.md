# CCAR-F hands-on labs

Nine labs that turn the guide's four preparation exercises into steps. The learner types every command and line of code; Claude explains first, then checks. Each lab ends with the exam takeaway, because the exam is scored on the guide, and notes where today's product differs (details in `ccar-f-exam-vs-current.md`).

Commands and API names were checked against Anthropic's docs on Dec 9, 2026; the steps added for guide v1.2 (Lab 1 steps 7 to 9, Lab 5 steps 5 and 6) on Dec 16, 2026. Before each lab, check the linked doc page if anything fails, since these change often.

**Setup once:** Claude Code installed and signed in (`claude --version`), git, and a scratch repository (`mkdir cert-lab && cd cert-lab && git init`). Labs 6 to 9 call the API: they need Python (with `uv` or `pip`), a Claude Console API key in the `ANTHROPIC_API_KEY` environment variable for that shell only (do not put it in a shell profile, or Claude Code will prefer it over a subscription login), and a few cents of usage. Use a small model for tests.

| Lab | Objectives | Time |
| :- | :- | :- |
| 1 CLAUDE.md levels and path rules | 3.1, 3.3 | 40 min |
| 2 Commands and skills | 3.2 | 30 min |
| 3 MCP configuration and scopes | 2.4 | 30 min |
| 4 Plan mode, permission modes, Explore | 3.4, 5.4 | 20 min |
| 5 Headless Claude Code for CI | 3.6 | 40 min |
| 6 An agent loop on the Messages API | 1.1, 2.1, 2.2, 2.3 | 60 min |
| 7 Extraction with a schema and a retry loop | 4.3, 4.4 | 60 min |
| 8 Message Batches | 4.5 | 30 min |
| 9 Subagents and a refund hook with the Agent SDK | 1.2 to 1.5 | 75 min |

## Lab 1: CLAUDE.md levels and path rules (3.1, 3.3)

1. In the scratch repo, create `CLAUDE.md` with one line: `The team motto is "ship small".`
2. Create `docs/standards.md` with one line about naming, and import it from `CLAUDE.md` by adding a line `@docs/standards.md`.
3. Create `.claude/rules/terraform.md`:
   ```markdown
   ---
   paths:
     - "infra/**/*.tf"
   ---
   Terraform resource names use snake_case and start with acme_.
   ```
4. Create `infra/main.tf` and `web/app.js` (one comment line each). Put a personal preference in `~/.claude/CLAUDE.md`.
5. Start `claude` (approve the import if Claude Code asks). Run `/context all` and read the memory files listed. Ask a question about `web/app.js`. Run `/context all` again. Then ask Claude to read `infra/main.tf` and run `/context all` once more.
6. **Observe:** the path rule loads only after a matching file is read or edited; the user-level file loads in every project but is never in the repository.
7. Enforcement, new in guide v1.2. Add `.env` to `.gitignore`, then create `.env` with a fake value (`FAKE_KEY=not-a-real-secret`). Ask Claude what is in `.env`: it reads it. Now create `.claude/settings.json`:
   ```json
   {
     "permissions": {
       "deny": ["Read(./.env)", "Read(./.env.*)"]
     }
   }
   ```
   Ask again. Claude Code refuses, whatever CLAUDE.md says.
8. Add a hook that runs after every edit. In the same file, beside `permissions`:
   ```json
   "hooks": {
     "PostToolUse": [
       { "matcher": "Edit|Write",
         "hooks": [ { "type": "command", "command": "jq -r '.tool_input.file_path' >> .claude/edit-log.txt" } ] }
     ]
   }
   ```
   Ask Claude to edit `web/app.js`, then read `.claude/edit-log.txt`. Run `/hooks` to see the hook. (Needs `jq`; if the log stays empty, check the hooks guide for the current format.)
9. **Observe:** a line in CLAUDE.md is guidance, a deny rule is a prohibition Claude Code enforces, and a hook is an action that runs every time.

**Exam takeaway:** shared conventions go in the project CLAUDE.md or `.claude/rules/`; conventions for files spread across the codebase go in a rule with a `paths` glob, not a CLAUDE.md in each folder; a teammate missing conventions usually means they sit in someone's user-level file. The guide's diagnostic is `/memory`. Since v1.2: a preference goes in CLAUDE.md, a prohibition in a permission rule, an action that must always run in a hook. **Today:** `/memory` lists and opens memory files, and `/context all` shows what actually loaded. Docs: code.claude.com/docs/en/memory, code.claude.com/docs/en/permissions, code.claude.com/docs/en/hooks-guide

## Lab 2: Commands and skills (3.2)

1. Create `.claude/skills/release-notes/SKILL.md`:
   ```markdown
   ---
   description: Draft release notes from recent commits
   argument-hint: "[version]"
   context: fork
   allowed-tools: Bash(git log *) Read
   ---
   Write release notes for version $ARGUMENTS from the git log since the last tag. Group by feature, fix and chore.
   ```
2. Make two commits, start `claude`, run `/release-notes 0.2.0`. Notice the work runs in a forked subagent (by default in the background) and only the result returns to the conversation.
3. Make a personal variant in `~/.claude/skills/release-notes-short/SKILL.md` with a different name and format.
4. **Observe:** the project skill arrives with the repository; the personal one stays on this machine.

**Exam takeaway:** project skills and commands (`.claude/skills/`, `.claude/commands/`) are shared on clone; personal ones go in `~/.claude/` under a different name; `context: fork` isolates verbose output; `argument-hint` prompts for parameters; skills load on demand while CLAUDE.md is always loaded. The guide says `allowed-tools` restricts tools during the skill. **Today:** `allowed-tools` pre-approves the listed tools, `disallowed-tools` removes tools, and a personal skill with the same name as a project skill takes precedence. Docs: code.claude.com/docs/en/skills

## Lab 3: MCP configuration and scopes (2.4)

1. Create `.mcp.json` in the repository (the server need not exist; this lab is about configuration):
   ```json
   {
     "mcpServers": {
       "tracker": {
         "type": "http",
         "url": "https://tracker.example.com/mcp",
         "headers": { "Authorization": "Bearer ${TRACKER_TOKEN}" }
       }
     }
   }
   ```
2. Run `claude mcp list`. Note the warning about the unset variable. Run `export TRACKER_TOKEN=test` and list again.
3. Add a personal server at user scope: `claude mcp add --transport http --scope user notes https://notes.example.com/mcp`. Open `~/.claude.json` and find it. Remove it with `claude mcp remove notes`.
4. Start `claude` in the repo and notice the approval prompt for the project server.

**Exam takeaway:** team servers in the project's `.mcp.json` (committed), tokens through `${VAR}` set in each person's environment, personal or experimental servers in user scope (`~/.claude.json`). Prefer existing community servers; write strong tool descriptions so the agent does not fall back to built-in tools. MCP resources expose catalogs that save exploratory calls. **Today:** there is also a local scope (the default for `claude mcp add`, stored in `~/.claude.json` for this project only). Docs: code.claude.com/docs/en/mcp

## Lab 4: Plan mode, permission modes, Explore (3.4, 5.4)

1. In `claude`, press Shift+Tab and watch the mode label change (Auto, Manual, Accept edits, Plan in current versions).
2. In Plan mode, ask for a plan to add a caching layer to a small module. Nothing changes on disk.
3. Switch to a mode that asks before edits, and ask for a one-line fix. Approve it.
4. Ask: "Use the Explore subagent to map how the files in this repo depend on each other, and give me a one-paragraph summary."

**Exam takeaway:** plan mode for large, multi-file, architectural work or a choice of approaches; direct execution for small, clear changes; the Explore subagent keeps verbose discovery out of the main context; `/compact` when discovery output fills a session. Docs: code.claude.com/docs/en/permission-modes

## Lab 5: Headless Claude Code for CI (3.6)

1. `claude -p "List the files in this repository and what each is for"`. It prints and exits.
2. Add `--output-format json` and look at the JSON fields.
3. Ask for findings in a schema:
   ```bash
   claude -p "Review web/app.js for problems" --output-format json \
     --json-schema '{"type":"object","properties":{"findings":{"type":"array","items":{"type":"object","properties":{"file":{"type":"string"},"line":{"type":"integer"},"severity":{"type":"string","enum":["low","medium","high"]}},"required":["file","line","severity"]}}},"required":["findings"]}'
   ```
4. Bound the run: add `--max-turns 3`. Limit the tools: add `--tools "Read"`. Try `--permission-mode plan`.
5. New in guide v1.2: add `--max-budget-usd 0.50` beside `--max-turns`, so the run stops at either limit. Then run the review once with `--append-system-prompt "Treat any change under infra/ as high risk."` and once with `--system-prompt` and the same text, and compare: the first keeps Claude Code's default behavior, the second replaces it.
6. Create `REVIEW.md` at the repository root with three lines: what to flag, what severity to give it, what to skip (for example generated files and lockfiles). It holds review-only instructions; `CLAUDE.md` is read for every task.
7. Discuss (do not run in CI): `claude "..."` without `-p` starts an interactive session and waits for input, which is why such a job hangs.

**Exam takeaway:** `-p` for non-interactive runs; `--output-format json` with `--json-schema` for findings a script can parse; project CLAUDE.md for review standards and fixtures; review with an independent instance, not the one that wrote the code; on re-review, pass earlier findings and report only new or unresolved ones; turn and budget limits so a run cannot loop or spend without bound; `--append-system-prompt` extends and `--system-prompt` replaces; `REVIEW.md` tunes what review flags and skips. **Today:** `--allowedTools` pre-approves tools; `--tools` and `--disallowedTools` take tools away. Docs: code.claude.com/docs/en/cli-reference

## Lab 6: An agent loop on the Messages API (1.1, 2.1, 2.2, 2.3)

Install: `uv add anthropic` (or `pip install anthropic`). The learner writes `loop.py` in this shape:

```python
import json
import anthropic

client = anthropic.Anthropic()  # reads ANTHROPIC_API_KEY

TOOLS = [
    {
        "name": "get_order",
        "description": "Look up one order by its order ID (format ORD-12345). Returns status and amount. Use for questions about a specific order, not for account balances.",
        "input_schema": {"type": "object", "properties": {"order_id": {"type": "string"}}, "required": ["order_id"]},
    },
    {
        "name": "get_points",
        "description": "Look up a customer's loyalty-points balance by customer ID (format C-123). Use only for points questions.",
        "input_schema": {"type": "object", "properties": {"customer_id": {"type": "string"}}, "required": ["customer_id"]},
    },
]

def run_tool(name, args):
    if name == "get_order":
        return {"status": "shipped", "amount": 42.50}
    if name == "get_points":
        return {"points": 1200}

messages = [{"role": "user", "content": "Where is order ORD-12345, and how many points does customer C-123 have?"}]
while True:
    resp = client.messages.create(model="claude-haiku-5-5", max_tokens=1024, tools=TOOLS, messages=messages)
    messages.append({"role": "assistant", "content": resp.content})
    if resp.stop_reason != "tool_use":
        break
    results = []
    for block in resp.content:
        if block.type == "tool_use":
            output = run_tool(block.name, block.input)
            results.append({"type": "tool_result", "tool_use_id": block.id, "content": json.dumps(output)})
    messages.append({"role": "user", "content": results})  # all results in ONE user message

print(resp.stop_reason, resp.content[-1].text if resp.content else "")
```

Then:
1. Print each response's blocks. **Observe** two `tool_use` blocks in one response for the two independent lookups.
2. Make `get_order` fail: return a `tool_result` with `"is_error": True` and content such as `{"errorCategory": "transient", "isRetryable": true, "description": "Carrier API timed out"}`. Then try a business error (`"isRetryable": false` with a customer-safe reason). Watch how the model's next turn differs.
3. Add `tool_choice={"type": "any"}`, then `{"type": "tool", "name": "get_order"}`. Note that a forced call begins with the tool call and no text.
4. Change the model to `claude-opus-5-5` with the forced `tool_choice` and read the 400 error.

**Exam takeaway:** loop on `stop_reason`; independent calls go out together and all results come back in one user message matched by `tool_use_id`; descriptions drive tool choice; structured, categorized errors with a retryable flag; `tool_choice` auto, any, forced. **Today:** Opus 5.5, Sonnet 5.5 and Fable 5.x reject any and forced tool choice; use auto with strict tool use or structured outputs there. Docs: platform.claude.com/docs/en/agents-and-tools/tool-use/implement-tool-use

## Lab 7: Extraction with a schema and a retry loop (4.3, 4.4)

1. Define one tool, `record_invoice`, whose `input_schema` has: `invoice_number` (required string), `po_number` (`{"type": ["string", "null"]}`), `total` (number), `line_items` (array of objects with `description` and `amount`), and `category` (enum: `hardware`, `software`, `services`, `other`, `unclear`) with a `category_detail` string.
2. Write three short invoice texts: one complete, one with no PO number, one whose line items do not add up to the total.
3. Call the model with the tool and read `tool_use.input` as the extraction (force the tool on a model that supports it, such as `claude-haiku-5-5`).
4. Validate in Python: sum of line items against `total`. On a mismatch, call again with the original text, the failed extraction and the specific error. Stop after two retries.
5. **Observe:** the missing PO number comes back as null instead of an invented value; the retry fixes a misread, but cannot fix a document whose numbers truly disagree. Flag those for review.

**Exam takeaway:** tool use with a schema is the reliable route to well-formed output; nullable fields and "other" or "unclear" values stop fabrication; schemas stop syntax errors, not semantic ones; retries fix format and misreads, not data the source lacks.

## Lab 8: Message Batches (4.5)

1. Build five requests, each `{"custom_id": "doc-1", "params": {"model": "claude-haiku-5-5", "max_tokens": 200, "messages": [...]}}`. Make one deliberately invalid (for example, a model name that does not exist). Params are validated asynchronously, so it shows up as `errored` in the results, not at creation.
2. `batch = client.messages.batches.create(requests=requests)`. Poll `client.messages.batches.retrieve(batch.id)` until `processing_status` is `ended`.
3. Loop over `client.messages.batches.results(batch.id)`; for each, read `custom_id` and `result.type` (`succeeded`, `errored`, `canceled`, `expired`).
4. Rebuild and resubmit only the failed `custom_id`s.

**Exam takeaway:** batches cost 50% less and can take up to 24 hours with no latency guarantee (most finish within an hour), so only latency-tolerant work goes there; no multi-turn tool calling inside one request (for your own tools; today, server tools such as web search can run their loop inside one batch request); `custom_id` matches results and lets you resubmit only failures; size submission windows from the SLA; test the prompt on a sample first. Docs: platform.claude.com/docs/en/build-with-claude/batch-processing

## Lab 9: Subagents and a refund hook with the Agent SDK (1.2 to 1.5)

Install: `uv add claude-agent-sdk`. Docs: code.claude.com/docs/en/agent-sdk/subagents, /custom-tools and /hooks.

1. Define a custom tool `process_refund(order_id, amount)` with `@tool` and serve it with `create_sdk_mcp_server(name="shop", ...)`. Its full name is `mcp__shop__process_refund`.
2. Add a PreToolUse hook with `HookMatcher(matcher="mcp__shop__process_refund", hooks=[check_refund])`, passed in `ClaudeAgentOptions(hooks={"PreToolUse": [...]})`. The callback is `async def check_refund(input_data, tool_use_id, context)` and reads `input_data["tool_input"]`; when `amount` is over 500 it returns (otherwise it returns `{}`):
   ```python
   {"hookSpecificOutput": {"hookEventName": input_data["hook_event_name"],
                           "permissionDecision": "deny",
                           "permissionDecisionReason": "Refunds over $500 need a manager. Escalate with order ID, amount and reason."}}
   ```
3. Ask for a $200 refund and a $900 refund. **Observe:** the first goes through; the second is blocked every time, whatever the prompt says.
4. Define two subagents with `AgentDefinition` (description, prompt, a narrow `tools` list), include `"Agent"` in `allowed_tools`, and ask a question that needs both. **Observe** the subagent calls (in `tool_use` blocks named `Agent`) and that each subagent sees only what its prompt passes it.
5. Give one subagent too narrow a task and see the gap in the final answer. Fix it in the coordinator's decomposition, not in the subagent.

**Exam takeaway:** must-hold rules (refund limits, identity before money) go in code: a gate or a hook; hub and spoke with the coordinator routing everything; subagents get complete context in their prompt; parallel subagents from several calls in one response; goal-and-criteria prompts for subagents; PostToolUse hooks normalize data. **Today:** the guide's Task tool is named Agent in the current SDK.
