# Claude Certified Architect - Foundations (CCAR-F)

Guide v1.2, effective December 2026. 60 scenario-based multiple-choice items, one answer each, 120 minutes, 2 minutes per item. Covers Claude Code, the Claude Agent SDK, the Claude API and MCP. Target candidate: a solution architect with about six months of hands-on work with the Claude APIs, Agent SDK, Claude Code and MCP.

The task statement titles below are the guide's. The notes under each are a study summary of the guide's knowledge and skills bullets, not the guide's text; check the PDF for exact wording. Where today's product differs from the guide, see `ccar-f-exam-vs-current.md`. The exam is scored on the guide.

## What v1.2 changed (for anyone who studied under v1.0 or v1.1)

- **Item format:** single answer only. Earlier versions also had multiple-response items.
- **Task 3.1:** settings permission rules and hooks are enforced configuration, where CLAUDE.md is guidance. New skill: choose CLAUDE.md, a permission rule or a hook by whether the requirement is a preference, a prohibition, or an action that must always run.
- **Task 3.6:** `--max-turns` and `--max-budget-usd` cap a non-interactive run; `--system-prompt` replaces the default system prompt and `--append-system-prompt` extends it; `REVIEW.md` holds instructions used only for code review.
- **Task 5.1:** every API request carries the complete conversation history; sliding windows; tool definitions consume context.
- **In-scope topics:** a new one, Claude Code enforcement and CI/CD controls; context window optimization now names sliding windows and tool definition size.
- Unchanged: the item count and time, the pass mark, the domains and weights, the six scenarios, the sample questions' subjects, the preparation exercises and the out-of-scope list.

## Scenarios

The exam shows 4 scenarios, drawn at random from these 6. Items are written inside a scenario.

1. **Customer support resolution agent** (Domains 1, 2, 5): an Agent SDK agent handling returns, billing and account issues through custom MCP tools; high first-contact resolution with sound escalation.
2. **Code generation with Claude Code** (3, 5): slash commands, CLAUDE.md, plan mode decisions.
3. **Multi-agent research system** (1, 2, 5): a coordinator with web-search, document-analysis, synthesis and report subagents; cited reports.
4. **Developer productivity with Claude** (2, 3, 1): an Agent SDK tool for exploring codebases and legacy systems, with built-in tools and MCP servers.
5. **Claude Code for continuous integration** (3, 4): review, test generation and pull-request feedback in CI with few false positives.
6. **Structured data extraction** (4, 5): unstructured documents to validated JSON, edge cases, downstream systems.

## Domain 1: Agentic Architecture & Orchestration (27%)

- **1.1 Design and implement agentic loops for autonomous task execution.** Loop on `stop_reason`: `tool_use` means run the tools, append the results, call again; `end_turn` means stop. The model chooses tools. Anti-patterns: parsing the text to decide it is done, an arbitrary iteration cap as the main stopping rule, treating any text as completion. Independent tool calls go out in one response and all results return together in the next user message.
- **1.2 Orchestrate multi-agent systems with coordinator-subagent patterns.** Hub and spoke: the coordinator handles all routing, communication and errors; subagents have isolated context and do not talk to each other. Choose subagents by query complexity; partition scope to avoid overlap. Too-narrow decomposition leaves gaps (the coordinator's fault). Evaluate the synthesis, re-delegate for gaps, re-synthesize.
- **1.3 Configure subagent invocation, context passing, and spawning.** The guide's mechanism is the Task tool, so the coordinator's allowedTools must include "Task". Subagents inherit nothing: pass complete context explicitly, with content kept separate from source metadata. Parallel subagents: several Task calls in one coordinator response. Coordinator prompts state goals and quality criteria, not step-by-step procedures. `fork_session` for divergent approaches from a shared baseline.
- **1.4 Implement multi-step workflows with enforcement and handoff patterns.** Prompts have a nonzero failure rate; when compliance must be guaranteed (identity before money moves), use a programmatic gate. Split multi-concern requests, investigate in parallel with shared context, synthesize one resolution. Structured handoff to humans: customer ID, root cause, amount, recommended action (the human has no transcript).
- **1.5 Apply Agent SDK hooks for tool call interception and data normalization.** PostToolUse hooks normalize tool results (dates, status codes) before the model reasons over them. Interception hooks block policy-violating calls (a refund over $500) and redirect to escalation. Hooks are deterministic; prompts are probabilistic.
- **1.6 Design task decomposition strategies for complex workflows.** Prompt chaining for fixed, predictable steps (per-file passes, then a cross-file pass). Dynamic, adaptive decomposition for open-ended work (map the legacy codebase, find high-impact areas, keep a prioritized plan that changes as findings arrive).
- **1.7 Manage session state, resumption, and forking.** `--resume <name>` when the earlier context is still mostly valid, telling the agent what changed. A new session with a structured summary when tool results are stale. Re-analyze only changed files. Fork for parallel explorations.

## Domain 2: Tool Design & MCP Integration (18%)

- **2.1 Design effective tool interfaces with clear descriptions and boundaries.** The description is the main signal for tool choice: inputs, formats, examples, edge cases, and when to use it rather than a similar tool. Rename or split overlapping tools. Keyword-heavy system prompt lines can override good descriptions.
- **2.2 Implement structured error responses for MCP tools.** `isError`, an error category (transient, validation, business, permission), `isRetryable`, a readable description. Business errors are not retryable and carry a customer-safe explanation. Recover transient failures locally; propagate only what cannot be fixed, with partial results. An access failure is not an empty result.
- **2.3 Distribute tools appropriately across agents and configure tool choice.** Too many tools (18 rather than 4 or 5) degrades selection; give each role its own set. Replace a generic tool with a constrained one (load_document for fetch_url). A narrow cross-role tool (verify_fact) for a frequent need. `tool_choice`: "auto" (model decides), "any" (must call some tool), forced `{"type": "tool", "name": ...}` (must call that one). Force the first step, run later steps in follow-up turns.
- **2.4 Integrate MCP servers into Claude Code and agent workflows.** Shared servers in the project's `.mcp.json`; personal or experimental ones in user scope (`~/.claude.json`); secrets through `${VAR}` expansion. All configured servers' tools are discovered at connection time and available together. MCP resources expose catalogs (documentation hierarchies, schemas) so agents need fewer exploratory calls. Prefer community servers for standard systems; build custom only for team-specific workflows. Strong descriptions keep the agent from falling back to built-in tools.
- **2.5 Select and apply built-in tools (Read, Write, Edit, Bash, Grep, Glob) effectively.** Grep searches contents; Glob matches paths. Grep for entry points, then Read to follow. Edit needs a unique match; the guide's fallback is Read plus Write. For wrapper modules, list the exported names, then search for each.

## Domain 3: Claude Code Configuration & Workflows (20%)

- **3.1 Configure CLAUDE.md files with appropriate hierarchy, scoping, and modular organization.** User level (`~/.claude/CLAUDE.md`, never shared), project level (root `CLAUDE.md` or `.claude/CLAUDE.md`, committed), directory level. `@import` for modular files; `.claude/rules/` for topic files; `/memory` to check which files apply. A teammate missing conventions usually means they live in someone's user-level file. **New in v1.2:** permission rules and hooks in settings files are enforced configuration; CLAUDE.md is not. Match the mechanism to the requirement: a preference goes in CLAUDE.md, a prohibition in a permission rule, an action that must always run in a hook.
- **3.2 Create and configure custom slash commands and skills.** `.claude/commands/` (shared) versus `~/.claude/commands/` (personal). Skills in `.claude/skills/` with `SKILL.md` frontmatter: `context: fork` (isolated subagent, keeps verbose output out of the main conversation), `allowed-tools` (the guide: restricts tool access during the skill), `argument-hint` (prompts for parameters). Personal variants in `~/.claude/skills/` under another name. Skills are on demand; CLAUDE.md is always loaded.
- **3.3 Apply path-specific rules for conditional convention loading.** `.claude/rules/` files with a `paths` glob (for example `terraform/**/*` or `**/*.test.tsx`) load only when matching files are worked on. Better than per-directory CLAUDE.md files for conventions spread across the codebase.
- **3.4 Determine when to use plan mode vs direct execution.** Plan mode for large, architectural, multi-file work or a choice among approaches; direct execution for small, clear changes. The Explore subagent keeps verbose discovery out of the main context. Often both: plan, then execute.
- **3.5 Apply iterative refinement techniques for progressive improvement.** Two or three concrete input and output examples when prose is read inconsistently; tests first, then feed back failures; the interview pattern (Claude asks you questions first); interacting problems in one detailed message, independent ones in sequence.
- **3.6 Integrate Claude Code into CI/CD pipelines.** `-p` (`--print`) so the job never waits for input; `--output-format json` with `--json-schema` for machine-parseable findings; CLAUDE.md for standards, fixtures and review criteria; an independent review instance, not the session that wrote the code; on re-review, pass prior findings and report only new or unresolved issues; give existing tests to avoid duplicates. **New in v1.2:** `--max-turns` and `--max-budget-usd` so a pipeline run cannot loop or spend without bound; `--append-system-prompt` to extend the default system prompt, `--system-prompt` to replace it; `REVIEW.md` for review-only instructions that tune what automated review flags and skips.

## Domain 4: Prompt Engineering & Structured Output (20%)

- **4.1 Design prompts with explicit criteria to improve precision and reduce false positives.** Categorical criteria (what to report, what to skip) with an example per severity beat "be conservative" or "high confidence only". Temporarily disable a noisy category while fixing it.
- **4.2 Apply few-shot prompting to improve output consistency and quality.** Two to four targeted examples, covering ambiguous cases and document variants, including a correct "field left empty" case.
- **4.3 Enforce structured output using tool use and JSON schemas.** Tool use with a JSON schema is the most reliable route to well-formed output. A schema removes syntax errors, not semantic ones. Required only for fields every document has; nullable for fields the source may lack; enum with "other" plus a detail field; an "unclear" value.
- **4.4 Implement validation, retry, and feedback loops for extraction quality.** Retry with the document, the failed extraction and the specific error. Retries fix format and structure, not data the source lacks. Semantic checks such as a calculated total against the stated total with a conflict flag. A `detected_pattern` field supports analysis of dismissed findings.
- **4.5 Design efficient batch processing strategies.** Message Batches API: 50% cheaper, up to 24 hours, no latency guarantee, no multi-turn tool calling inside a request. Only for latency-tolerant work. `custom_id` to match results and resubmit only failures. Size submission windows from the SLA (a 30-hour SLA leaves windows of a few hours). Refine the prompt on a sample first.
- **4.6 Design multi-instance and multi-pass review architectures.** Self-review in the generating session is weak; use an independent instance. Per-file passes for local issues plus a cross-file integration pass.

## Domain 5: Context Management & Reliability (15%)

- **5.1 Manage conversation context to preserve critical information across long interactions.** Summaries flatten amounts and dates; keep a case facts block outside the summarized history. Trim verbose tool results. Key findings first, with headers (lost in the middle). Upstream agents return structured data, not long reasoning. **New in v1.2:** each request must carry the complete conversation history; sliding windows over history and retrieved results; tool definitions consume context too.
- **5.2 Design effective escalation and ambiguity resolution patterns.** Escalate at once on an explicit request for a human; escalate on a policy gap or when no progress is possible. Sentiment and self-reported confidence are poor triggers. Several matching records: ask for another identifier. Explicit criteria with examples.
- **5.3 Implement error propagation strategies across multi-agent systems.** Return the failure type, the attempted query, partial results and alternatives. Neither silent suppression nor killing the whole workflow.
- **5.4 Manage context effectively in large codebase exploration.** Drift into "typical patterns" signals degradation. Scratchpad files for key findings; subagents for verbose exploration; phase summaries; `/compact`; exported state plus a manifest for crash recovery.
- **5.5 Design human review workflows and confidence calibration.** Aggregate accuracy hides weak segments: measure by document type and field. Field-level confidence calibrated on a labeled set routes review; stratified random sampling audits the high-confidence remainder.
- **5.6 Preserve information provenance and handle uncertainty in multi-source synthesis.** Claim-source mappings that survive synthesis; keep conflicting values with attribution and dates (a difference in time is not a contradiction); separate established from contested; render by content type (tables for figures, prose for news, lists for findings).

## Topics the guide lists as in scope

MCP server configuration (project versus user scope, environment variable expansion, several servers at once); error handling and propagation; escalation decisions; CLAUDE.md configuration (hierarchy, `@import`, `.claude/rules/` with globs); Claude Code enforcement and CI/CD controls (settings permissions, hooks, turn and spend limits, system prompt flags, `REVIEW.md`; new in v1.2); custom commands and skills (scope, `context: fork`, `allowed-tools`, `argument-hint`); plan mode versus direct execution; iterative refinement; structured output via tool use (schema design, `tool_choice`, nullable fields); few-shot prompting; batch processing; context window optimization (including sliding windows and tool definition size); human review workflows; information provenance.

## Out of scope (the guide says these will not appear)

Fine-tuning or training custom models; Claude API authentication, billing or account management; detailed implementation of specific languages or frameworks beyond tool and schema configuration; deploying or hosting MCP servers; Claude's internal architecture, training or weights; Constitutional AI, RLHF or safety training methods; embedding models or vector database details; computer use; vision and image analysis; streaming API implementation or server-sent events; rate limiting, quotas or API pricing calculations; OAuth, API key rotation or authentication protocols; specific cloud provider configurations; performance benchmarking or model comparison metrics; prompt caching details beyond knowing it exists; token counting or tokenization.

## The guide's preparation exercises

1. Build a multi-tool agent with escalation logic.
2. Configure Claude Code for a team development workflow.
3. Build a structured data extraction pipeline.
4. Design and debug a multi-agent research pipeline.

`ccar-f-labs.md` turns these into step-by-step labs.

## Lessons from the guide's 12 sample questions

Gate refunds in code, not the prompt. Expand tool descriptions first. Explicit escalation criteria with examples. Shared commands go in `.claude/commands/`. Plan mode for splitting a monolith. Path rules for scattered test files. Narrow decomposition is the coordinator's fault. Return structured error context on a timeout. A scoped verify_fact tool for the synthesis agent. `-p` for a CI job that hangs. Batch only the overnight report. Per-file plus cross-file passes for a 14-file review.
