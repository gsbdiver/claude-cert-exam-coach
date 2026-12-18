# CCAR-F glossary

For drills (term to meaning and meaning to term) and flashcards. Definitions follow the exam guide. A "Today" line flags where the current product differs (see `ccar-f-exam-vs-current.md`).

## Domain 1: Agentic Architecture & Orchestration (27%)

- **stop_reason: tool_use**: The API's signal that Claude wants one or more tools run. The loop runs them, appends the results, and calls Claude again.
- **stop_reason: end_turn**: The API's signal that Claude has finished its answer. The only reliable reason for an agentic loop to stop.
- **Parallel tool calls**: Several tool_use blocks in ONE assistant response, for independent subtasks. All their tool_result blocks go back together in ONE user message, each matched by tool_use_id.
- **Task tool**: The tool a coordinator uses to spawn a subagent. It only works if the coordinator's allowedTools includes it. *Today:* Guide name. In the current Agent SDK the tool is named Agent (shown as Task in the init tool list).
- **allowedTools**: The list of tools an agent may use. A coordinator that cannot spawn subagents is usually missing 'Task' here. *Today:* In the current SDK and CLI, allowed tools are pre-approved (no permission prompt); the tools option or disallowed tools limit what is available.
- **AgentDefinition**: The configuration for one subagent type: its description, system prompt and tool restrictions.
- **fork_session**: Creates an independent branch from a shared baseline so two approaches can be explored without contaminating each other.
- **--resume <session-name>**: Continues a named earlier session with its context. Right when the prior context is still mostly valid.
- **PostToolUse hook**: Code that runs after a tool returns and before the model sees the result. Used to normalize formats (timestamps, status codes) deterministically.
- **Hub-and-spoke**: The coordinator sits in the middle: all subagent communication, routing and error handling go through it. Subagents do not talk to each other.
- **Prompt chaining**: A fixed sequence of steps known in advance, such as review each file, then one cross-file pass. Right for predictable work.
- **Dynamic (adaptive) decomposition**: Subtasks are generated from what each step discovers, so the plan changes as findings come in. Right for open-ended investigation.
- **Programmatic prerequisite (gate)**: Code that blocks a tool until an earlier step has succeeded, such as no process_refund until get_customer returns a verified ID. Deterministic, unlike a prompt.
- **Goal-oriented delegation**: The coordinator tells a subagent the goal and the quality criteria, not a step-by-step procedure, so the subagent can adapt.
- **disallowed tools**: The option that removes tools (or denies matching calls). The way to take tools away from an agent, a skill or a CLI run in the current product.

## Domain 2: Tool Design & MCP Integration (18%)

- **isError**: The MCP flag on a tool result that tells the agent the tool call failed.
- **errorCategory**: Structured metadata naming the kind of failure: transient, validation, permission (and business for policy violations).
- **isRetryable**: A boolean on a structured error that tells the agent whether trying again can help.
- **tool_choice: auto**: Claude decides whether to call a tool. It may answer in plain text instead.
- **tool_choice: any**: Claude must call a tool but picks which one. Use when a tool call is required and the right tool depends on the input. *Today:* Current models Opus 5.5, Sonnet 5.5 and Fable 5.x reject any and forced tool choice with a 400 error; Opus 5 and Haiku 5.5 accept them. The exam follows the guide.
- **Forced tool_choice**: {type: tool, name: ...}. Claude must call that named tool. Use when one specific tool has to run first. *Today:* Same current-model limit as any. Alternative today: auto with strict tool use, or structured outputs.
- **.mcp.json**: Project-scoped MCP server configuration, committed to the repository and shared with the team.
- **~/.claude.json**: User-scoped MCP server configuration: personal or experimental servers, not shared with teammates. *Today:* Current Claude Code also keeps local-scope servers here (the default scope for claude mcp add), keyed by project path.
- **${VAR} expansion in .mcp.json**: Environment variable expansion, such as ${GITHUB_TOKEN}, that keeps secrets out of version control while the server config is shared.
- **MCP resource**: Read-only content a server exposes as a catalog (issue summaries, doc hierarchies, database schemas) so the agent sees what exists without exploratory tool calls.
- **Grep**: Built-in tool that searches file CONTENTS for a pattern: a function name, an error message, an import. *Today:* Current Claude Code on macOS and Linux searches with grep through Bash instead of a separate Grep tool. Same idea.
- **Glob**: Built-in tool that matches file PATHS by name or extension pattern, such as **/*.test.tsx. *Today:* Current Claude Code on macOS and Linux uses find through Bash instead of a separate Glob tool. Same idea.
- **Edit**: Built-in tool for a targeted change located by a unique text match. If the match is not unique, fall back to Read plus Write. *Today:* Current Claude Code: a non-unique match is fixed with a longer unique string or replace_all. The guide answer is Read plus Write.
- **is_error (Messages API)**: The flag on a tool_result block in the Claude API that marks a failed tool call. MCP tool results use isError; the in-process Agent SDK tools in Python return "is_error": True.
- **Local scope (MCP, Claude Code)**: The default scope for claude mcp add: available only to you, only in the current project, stored in ~/.claude.json. Not in the guide, which names project and user scope.

## Domain 3: Claude Code Configuration & Workflows (20%)

- **~/.claude/CLAUDE.md**: User-level memory: personal instructions for every project on this machine. Not in version control, so teammates never get it.
- **Project CLAUDE.md**: The repository's shared instructions, at the root or in .claude/CLAUDE.md. Committed, so every clone loads it.
- **@import**: The syntax that pulls another file into a CLAUDE.md, so standards live in modular files.
- **.claude/rules/**: A folder of topic-specific rule files, an alternative to one huge CLAUDE.md. Files can be scoped to paths.
- **paths: frontmatter**: YAML at the top of a .claude/rules/ file listing glob patterns. The rule loads only when a matching file is being worked on.
- **/memory**: The command for checking which memory files apply. First stop when Claude Code behaves inconsistently between people or folders. *Today:* Current Claude Code: /memory lists and opens memory files; /context all shows which ones actually loaded.
- **.claude/commands/**: Project slash commands, committed and shared with everyone who clones the repository. The personal version is ~/.claude/commands/.
- **SKILL.md**: The file that defines a skill in .claude/skills/. Its frontmatter can set context: fork, allowed-tools and argument-hint.
- **context: fork**: Skill frontmatter that runs the skill in an isolated subagent, so verbose output does not fill the main conversation.
- **allowed-tools (skill frontmatter)**: In the guide: restricts which tools a skill may use while it runs. *Today:* Current Claude Code: pre-approves the listed tools (no permission prompt) and does not remove other tools; disallowed-tools removes tools.
- **argument-hint**: Skill frontmatter that tells the developer which arguments to give when the skill is invoked without them.
- **Plan mode**: Explore and design before any change. Right for large, architectural, multi-file work or when there are several valid approaches.
- **Explore subagent**: Does verbose discovery in its own context and returns a summary, which protects the main context window.
- **-p (--print)**: Runs Claude Code non-interactively: it prints the result and exits. Without it a CI job hangs waiting for input.
- **--output-format json**: Makes headless Claude Code return machine-readable JSON. Pair it with --json-schema for findings a pipeline can parse.
- **--json-schema**: Gives headless Claude Code a JSON Schema that the output must match. Used with --output-format json.
- **--max-turns**: Caps the number of agentic turns in print (headless) mode, so an automated run cannot go on forever.
- **Interview pattern**: Have Claude ask YOU questions before it builds, to surface considerations in an unfamiliar domain.
- **Test-driven iteration**: Write the tests first, then feed the failures back to guide each improvement.
- **Permission rules**: Allow, ask and deny rules in a settings file. Claude Code enforces them, not the model. Checked deny first, then ask, then allow, so a deny always wins. *Today:* Written as Tool or Tool(specifier) in the permissions block of a settings file, for example Read(./.env) or Bash(git push *).
- **.claude/settings.json**: The project's shared settings file, committed to git. It holds the team's permission rules and hooks, so every clone gets them.
- **Hook (Claude Code)**: A shell command Claude Code runs at a fixed point, such as before or after a tool call. It runs every time, whatever the model decides. Registered in a settings file. *Today:* In Claude Code the event before a tool call is PreToolUse (it can block the call) and the one after is PostToolUse. The guide names only PostToolUse.
- **Enforced configuration**: The guide's phrase for settings permission rules and hooks: Claude Code applies them itself. CLAUDE.md, by contrast, is guidance the model reads and usually follows.
- **--max-budget-usd**: Print-mode flag that stops a headless run once its estimated spend reaches a dollar amount. Its partner flag caps the number of turns.
- **--system-prompt**: Flag that replaces Claude Code's entire default system prompt with your text. The built-in tool guidance goes with it, so you own everything the run still needs.
- **--append-system-prompt**: Flag that adds your text to the end of Claude Code's default system prompt. Claude Code keeps its normal behavior and also follows your extra instructions.
- **REVIEW.md**: A file at the repository root with instructions used only for code review: what to flag, at what severity and what to skip. CLAUDE.md applies to every task, reviews included.
- **CLAUDE.local.md**: Personal, per-project instructions next to CLAUDE.md, kept out of git. Not named in the guide.

## Domain 4: Prompt Engineering & Structured Output (20%)

- **Few-shot examples**: 2 to 4 targeted examples in the prompt. The most effective fix when detailed instructions still give inconsistent output.
- **Nullable field**: A schema field allowed to be null. Lets the model say 'not in the source' instead of inventing a value.
- **Enum with 'other' plus detail**: An enum that includes 'other' and a free-text detail field, so new categories are captured instead of forced into a wrong value.
- **Enum value 'unclear'**: An explicit enum value for ambiguous cases, so the model does not have to guess between real categories.
- **custom_id**: The Batches API field that ties each result back to its request. Used to find and resubmit only the failures.
- **Message Batches API**: Asynchronous processing: 50% cheaper, up to 24 hours, no latency guarantee, and no multi-turn tool calling inside one request.
- **Semantic error**: Output that fits the schema but is wrong in meaning: totals that do not add up, a value in the wrong field. A strict schema cannot catch it.
- **Validation-retry loop**: Validate the output, and on failure resend the original document, the failed extraction and the specific errors. Works for format errors, not for data the source lacks.
- **Independent review instance**: A second Claude instance without the generator's reasoning. It catches more than asking the same session to review its own work.

## Domain 5: Context Management & Reliability (15%)

- **Case facts block**: A persistent block of transactional facts (amounts, dates, order numbers, statuses) kept outside the summarized history.
- **Lost in the middle**: Models attend well to the start and end of a long input and may miss the middle. Put key findings first and use section headers.
- **/compact**: The command that condenses the conversation to reclaim context when discovery output has filled the session.
- **Scratchpad file**: A file where the agent writes key findings so they survive context limits and compaction.
- **Manifest**: The index a coordinator loads on resume to find the state each agent exported. The basis of crash recovery.
- **Stratified random sampling**: Sampling within each segment (document type, field, confidence band) to measure error rates, including among high-confidence extractions.
- **Field-level confidence**: A confidence score per extracted field, calibrated against a labeled validation set and used to route review.
- **Claim-source mapping**: Structured pairs of each claim with its source (URL, document name, excerpt, date) that survive synthesis.
- **Access failure vs valid empty result**: A timeout or permission error needs a retry decision. A successful query with no matches is an answer. Never report one as the other.
- **Sliding window**: Keeping only the most recent turns or results in each request and dropping the oldest. It bounds context growth; whatever slides out is gone unless it was saved elsewhere.
- **Tool definitions (context cost)**: Every tool's name, description and input schema is sent with each request and counts against the context window, whether or not the tool is called.
- **Stateless API**: The Messages API keeps nothing between requests. Each request must carry the full conversation so far, including tool calls and tool results.

## Contrast cards

Question on the front, points on the back, hook last. Good for spoken drills.

**How do you get parallel tool calls, and how do the results go back?** (Domain 1)
- Claude emits several tool_use blocks in one response when the subtasks are independent
- You run them (concurrently if you like) and return ALL tool_result blocks in one user message
- Each result is matched by tool_use_id; results come before any text
- Splitting results across messages teaches the model to stop calling in parallel
- Hook: One turn out, one message back.

**Name the three agentic-loop anti-patterns in the guide.** (Domain 1)
- Parsing the assistant's text to decide the loop is done
- An arbitrary iteration cap as the main stopping rule
- Treating any assistant text as a completion signal
- Hook: The loop ends on stop_reason, never on words.

**What must a subagent prompt contain, and why?** (Domain 1)
- Everything it needs: the complete prior findings, structured data and source metadata
- Because a subagent has isolated context: it inherits nothing from the coordinator
- Keep content and metadata (URLs, document names, pages) separate so attribution survives
- Hook: If it is not in the prompt, the subagent does not know it.

**Goal-oriented versus procedural delegation: which, and what does the coordinator keep?** (Domain 1)
- State the research goal and the quality criteria, not the steps
- The subagent adapts its method to what it finds
- The coordinator keeps visibility: everything still routes through it
- Hook: Give the destination, not the turn-by-turn.

**How does a coordinator spawn subagents in parallel?** (Domain 1)
- By emitting multiple Task calls in a single coordinator response
- Its allowedTools must include 'Task'
- Hook: Many Task calls, one response.
- Today: the Agent SDK tool is named Agent; include Agent in allowed tools.

**When is a prompt instruction not enough, and what replaces it?** (Domain 1)
- When compliance must be guaranteed: identity checks before money moves, refund limits
- Prompts are probabilistic and have a nonzero failure rate
- Use code: a prerequisite gate or a hook that blocks the call and redirects to escalation
- Hook: Must happen = code. Should happen = prompt.

**What goes in a handoff to a human agent?** (Domain 1)
- Customer ID and details
- Root cause
- Amount involved (such as the refund)
- Recommended action
- The human does not have the transcript

**Prompt chaining or dynamic decomposition?** (Domain 1)
- Chaining: the steps are known in advance (per-file review, then a cross-file pass)
- Dynamic: open-ended work where each finding changes what to do next (adding tests to a legacy codebase)
- Dynamic sequence: map the structure, find high-impact areas, build a prioritized plan that adapts
- Hook: Known path, chain. Unknown path, adapt.

**Resume the session or start fresh?** (Domain 1)
- Resume (--resume) when the earlier context is still mostly valid, and tell the agent what files changed
- Start a new session with a structured summary when the old tool results are stale
- Re-analyze only the changed files, not the whole codebase

**The three tool_choice settings: what does each guarantee?** (Domain 2)
- auto: nothing. Claude may answer in text
- any: a tool call, Claude picks which tool
- forced {type: tool, name}: that exact tool is called
- Hook: auto may, any must, forced must-this-one.
- Today: Opus 5.5, Sonnet 5.5 and Fable 5.x reject any and forced tool choice; the exam follows the guide.

**One extraction must run before enrichment. How do you sequence it?** (Domain 2)
- Force the first tool with tool_choice {type: tool, name: extract_metadata}
- Run the later steps in follow-up turns, once the prerequisite data is back
- Do not rely on a prompt to keep the order
- Hook: Force the first step, then let the next turn follow.
- Today: on models that reject forced tool choice, enforce the order in code (call the first step yourself, or gate the second tool).

**An agent has 18 tools and picks badly. What does the guide say?** (Domain 2)
- Too many tools degrades selection: give each agent the 4 or 5 its role needs
- Out-of-role tools get misused (a synthesis agent starts searching the web)
- Add a narrow cross-role tool only for a high-frequency need, such as verify_fact

**Where does an MCP server get configured, and how are secrets kept out of git?** (Domain 2)
- Shared team server: project scope, .mcp.json in the repository
- Personal or experimental server: user scope, ~/.claude.json
- Tokens: ${VAR} expansion in .mcp.json, value set in each person's environment
- Tools from every configured server are discovered at connection time and are all available together
- Hook: Team in the repo, mine in my home, secrets in the environment.

**Build a custom MCP server or use a community one?** (Domain 2)
- Prefer an existing community server for standard systems such as Jira
- Build custom only for team-specific workflows
- Write strong tool descriptions so the agent does not fall back to built-in Grep

**What makes an MCP error useful to an agent?** (Domain 2)
- isError set
- errorCategory: transient, validation, permission (business for policy)
- isRetryable true or false
- A readable explanation; for a business rule, one the customer can be told
- Subagents retry transient failures locally and pass up only what they could not fix, with partial results

**How do you explore an unfamiliar codebase without filling the context?** (Domain 2)
- Grep for entry points, then Read to follow imports and trace the flow
- Glob to find files by name or extension
- Do not read everything up front
- For wrapper modules: list the exported names, then search for each
- Hook: Grep to find, Read to follow, Glob for names.
- Today: Claude Code on macOS and Linux runs grep and find through Bash for this.

**What does a Claude Code review job in CI need?** (Domain 3)
- -p so it never waits for input
- --output-format json with --json-schema so the findings can be parsed and posted as inline PR comments
- The project's CLAUDE.md for standards and review criteria
- An independent instance: not the session that wrote the code
- On re-review: pass the earlier findings and report only new or unresolved issues
- Hook: Print, parse, project rules, fresh eyes.

**Which headless flags stop a CI run from running away or doing too much?** (Domain 3)
- --max-turns caps the agentic turns in print mode
- --max-budget-usd stops the run once its estimated spend reaches a dollar amount
- --permission-mode sets how permissions are handled, such as plan
- --allowedTools lists the tools that may run without a prompt
- To take tools away, use --tools (built-ins) or --disallowedTools; --allowedTools only pre-approves
- Hook: Turns, dollars, mode, tools.

**Three iterative-refinement techniques from the guide, and how to report several problems.** (Domain 3)
- Concrete input and output examples (2 or 3) when prose is read inconsistently
- Tests first, then share the failures
- The interview pattern: Claude asks you questions before building
- Problems that interact: one detailed message. Independent problems: fix one after another
- Hook: Show examples, test first, be interviewed.

**Plan mode or direct execution?** (Domain 3)
- Plan mode: restructuring, a migration touching dozens of files, a choice between approaches
- Direct: one clear, small change such as a single validation check or a bug with a clear stack trace
- Often both: plan mode to investigate, direct execution to implement

**A new teammate's Claude Code ignores the team conventions. First suspect?** (Domain 3)
- The conventions live in someone's user-level ~/.claude/CLAUDE.md, which is not shared
- Check with /memory which files are loaded
- Fix: move them into the project CLAUDE.md or .claude/rules/
- Today: /context all shows which memory files actually loaded.

**Conventions for test files scattered across the codebase: where do they go?** (Domain 3)
- .claude/rules/ file with paths frontmatter, such as **/*.test.tsx
- It loads only when a matching file is edited
- Better than a CLAUDE.md in every directory

**Skill or CLAUDE.md?** (Domain 3)
- Skill: an on-demand, task-specific workflow
- CLAUDE.md: standards that should always be loaded
- A personal variant of a team skill goes in ~/.claude/skills/ under a different name

**How do you design an extraction schema so the model does not invent data?** (Domain 4)
- Required only for fields every document has
- Optional or nullable for fields the source may lack
- Enum with 'unclear' for ambiguous cases
- Enum with 'other' plus a detail string for categories you did not foresee
- Format normalization rules go in the prompt alongside the schema
- Hook: Give it an honest way to say 'not here'.

**What does a strict JSON schema fix, and what does it not?** (Domain 4)
- Fixes syntax: no malformed JSON, no missing required keys
- Does not fix meaning: totals that do not sum, values in the wrong field
- Catch those with validation, such as calculated_total against stated_total and a conflict_detected flag

**When does a retry help an extraction, and when is it wasted?** (Domain 4)
- Helps: format and structural errors, when you append the specific validation error
- Wasted: the information is not in the source document
- Send back the original document, the failed extraction and the errors

**Batches API or synchronous Messages API?** (Domain 4)
- Batch: latency-tolerant work (overnight reports, weekly audits, nightly test generation); 50% cheaper, up to 24 hours, no latency SLA
- Synchronous: anything blocking, such as a pre-merge check
- Batch cannot do multi-turn tool calling inside a request
- Size the submission window from the SLA: a 30-hour SLA with 24-hour processing leaves windows of about 4 hours

**A review prompt produces too many false positives. What works and what does not?** (Domain 4)
- Works: explicit categories of what to report and what to skip, with code examples per severity
- Works: temporarily disable the noisy category while you fix its prompt
- Does not work: 'be conservative' or 'only high-confidence findings'

**How should extractions be routed to human reviewers?** (Domain 5)
- By field-level confidence, calibrated against a labeled validation set
- Low-confidence and contradictory extractions go to people first
- Check accuracy by document type and field before cutting review: 97% overall can hide a bad segment
- Keep a stratified random sample of high-confidence items to find new error patterns
- Hook: Route by calibrated confidence, audit by strata.

**A long codebase session starts giving vague, 'typical pattern' answers. What do you do?** (Domain 5)
- Write key findings to a scratchpad file
- Delegate verbose exploration to subagents and keep the main agent coordinating
- Summarize each phase and inject the summary into the next
- Use /compact when discovery output fills the session
- For crash recovery: each agent exports state, the coordinator loads a manifest
- Hook: Write it down, hand it off, compact.

**When does a support agent escalate?** (Domain 5)
- The customer explicitly asks for a human: immediately, without investigating first
- Policy is silent or an exception is needed
- No meaningful progress is possible
- Not a trigger: sentiment, or the model's own confidence
- Frustrated but fixable: acknowledge, offer the fix, escalate if they ask again

**A subagent's search times out. What does it return?** (Domain 5)
- Structured error context: failure type, the attempted query, partial results, alternatives
- Not a generic 'search unavailable'
- Not an empty result marked as success
- Not a failure that kills the whole workflow

**Two credible sources give different statistics. What does the synthesis do?** (Domain 5)
- Keeps both, each with its source and date
- Does not pick one or average them
- Dates matter: a difference in time is not a contradiction
- Separates well-established findings from contested ones

**How do you keep exact numbers alive in a long support conversation?** (Domain 5)
- A persistent case facts block outside the summarized history
- Trim tool output to the fields that matter before it accumulates
- Key findings first, with section headers
- Summaries flatten amounts, dates and promises into vague text

**A requirement is a preference, a prohibition, or an action that must always run. Where does each go?** (Domain 3)
- Preference or convention (style, naming, how tests are written): CLAUDE.md or a .claude/rules/ file. Guidance the model usually follows
- Prohibition (never read .env, never push, never touch production): a deny permission rule in a settings file. Claude Code enforces it
- An action that must run every time (format after each edit, scan each file written): a hook
- For the whole team: put the rules and hooks in .claude/settings.json and commit it
- Hook: Prefer: CLAUDE.md. Prohibit: deny rule. Always run: hook.

**Why is an instruction in CLAUDE.md not enforcement?** (Domain 3)
- CLAUDE.md is context. It shapes what Claude tries to do, and it misses some of the time
- Permission rules are applied by Claude Code itself, outside the model
- Order of checking: deny, then ask, then allow. A deny from any settings file beats an allow from another
- Hooks run as shell commands at fixed points, whatever the model decides
- Hook: Guidance is read. Rules and hooks are enforced.

**--system-prompt or --append-system-prompt?** (Domain 3)
- --append-system-prompt adds your text after Claude Code's default prompt: still Claude Code, plus your rules
- --system-prompt replaces the whole default prompt: the built-in tool guidance goes and you own everything
- A CI review or test job that should still behave like Claude Code: append
- A different identity, or a pipeline step that is not a coding agent: replace
- Hook: Append to extend. Replace to start over.

**REVIEW.md or CLAUDE.md?** (Domain 3)
- REVIEW.md: instructions for code review only. What to flag, at what severity, what to skip
- CLAUDE.md: project context for every task, reviews included
- Too many nits, comments on generated files, the wrong things marked important: tune REVIEW.md
- A rule that coding sessions must follow too: CLAUDE.md
- Hook: Review-only goes in REVIEW.md.

**How do you make sure a headless run cannot loop or spend without limit?** (Domain 3)
- --max-turns caps the number of agentic turns. There is no limit by default
- --max-budget-usd stops the run once its estimated spend reaches a dollar amount
- Both are print-mode (-p) flags, enforced by Claude Code
- They limit how long a run goes on. What it may do is a matter of tools and permission rules
- Hook: Turns and dollars cap how long. Permissions cap what.

**What uses up the context window besides the conversation text?** (Domain 5)
- Every tool definition (name, description, schema) is sent with each request, called or not
- Tool results pile up and are usually far bigger than the part that matters
- The API is stateless: each request carries the full history again
- Fixes: fewer, role-scoped tools; trimmed tool results; a sliding window or summary for old turns, with exact facts pinned in a case facts block
- Hook: Tools, results and history ride along on every request.

**A sliding window over the history: what does it buy and what does it cost?** (Domain 5)
- It keeps the most recent turns or results and drops the oldest, so the request stops growing
- Cost: whatever slides out is gone. A refund amount promised in turn 3 is lost by turn 30
- So pin what must survive (IDs, amounts, dates, commitments) in a case facts block outside the window
- The same idea works for retrieved results: keep the latest relevant ones, and keep notes on the rest
- Hook: Window the chatter, pin the facts.
