# CCAR-F: where the guide and today's product differ

The CCAR-F guide's content dates from July 2026. Claude Code, the Agent SDK and the models have moved since. **The exam is scored on the guide**, so answer exam items the guide's way. In labs, expect today's behavior. Checked against Anthropic's docs on Dec 9, 2026; re-check before teaching a lab, because these keep changing.

| Topic | What the guide (and the exam) says | What the learner sees today |
| :- | :- | :- |
| Spawning subagents | The Task tool; the coordinator's allowedTools must include "Task" | The Agent SDK's tool is named `Agent` in `tool_use` blocks (it still appears as "Task" in the init tool list, and versions before Claude Code v2.1.63 used "Task"). Put `Agent` in allowed tools. |
| `allowed-tools` in skill frontmatter | Restricts tool access while the skill runs | Pre-approves the listed tools (no permission prompt). It does not take other tools away; `disallowed-tools` does. |
| Limiting tools in a CI run | Restrict the allowed tools | `--allowedTools` pre-approves. To limit what is available, use `--tools` (built-ins) or `--disallowedTools`. |
| `tool_choice` "any" and forced tool | Valid ways to guarantee a tool call or a specific first tool | On Claude Opus 5.5, Sonnet 5.5, Fable 5.1 and 5.2 (and Mythos), "any" and "tool" return a 400 error. Claude Opus 5 and Haiku 5.5 accept them (a forced call skips thinking). Manual extended thinking rejects them. Alternatives: "auto" with strict tool use, or structured outputs. |
| Grep and Glob | Built-in tools to choose between | On macOS, Linux and WSL, Claude Code leaves Grep and Glob out of the default tool set and searches with `find` and `grep` through Bash. The method (search contents, then follow with Read) is unchanged. |
| Edit with a non-unique match | Fall back to Read plus Write | Edit uses a longer, unique `old_string` or `replace_all`. |
| `/memory` | Verify which memory files are loaded | `/memory` lists memory file locations (even files that do not exist yet) and opens them. `/context all` shows which files actually loaded. |
| MCP scopes | Project (`.mcp.json`) and user (`~/.claude.json`) | Three scopes: local (the default for `claude mcp add`, stored in `~/.claude.json` under the project's path), project (`.mcp.json`) and user (`~/.claude.json`). Claude Code asks for approval before using project servers in interactive sessions. An unset `${VAR}` stays as literal text, and `claude mcp list` warns. |
| CLAUDE.md levels | User, project, directory | Also `CLAUDE.local.md` (personal, per project, gitignored), a managed policy file, user-level rules in `~/.claude/rules/`, and `AGENTS.md` when no CLAUDE.md exists. `@import` nests up to four levels. |
| Batches and tool use | A batch request cannot do multi-turn tool calling | Still true for your own (client) tools. Server tools (web search, web fetch, code execution, MCP connector) run their loop inside one batch request. Results are available for 29 days; most batches finish within an hour, and a batch expires if not done in 24 hours. |
| PostToolUse normalization | Hooks normalize tool results before the model sees them | Supported in the Agent SDK: a PostToolUse hook can return `updatedToolOutput` to replace the output, or `additionalContext` to add to it. |
| Permission modes | Plan mode versus direct execution | The Claude Code mode cycle (Shift+Tab) shows Auto, Manual, Accept edits and Plan. Auto is now the default in recent versions. |

When a learner hits one of these in a lab, explain both sides in one or two sentences and move on. Do not change answer keys to match the product.
