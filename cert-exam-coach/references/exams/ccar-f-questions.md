# CCAR-F question bank (93 items)

Original items written from the CCAR-F exam guide (v1.1, content of July 2026). None comes from a live exam. Each item maps to the guide's task statements. Answer keys follow the guide; "Today" notes flag where current products behave differently.

How to use:
- Show one item at a time without the answer. Reveal the key, explanation and decode note only after the learner answers (Learn mode) or at the end (Exam mode).
- Baseline: the 20 B items in the first or second session.
- Practice: the 43 P items by objective, as the plan reaches each one.
- Timed set A: the 30 A items at full pace (60 minutes) in the final week. Do not show them earlier.
- Write timed set B (30 new items, same domain mix: D1 8, D2 5, D3 6, D4 6, D5 5) with `../question-writing.md` before it is due.

## Baseline set (20 items, Learn mode, first or second session)

### B01 | Domain 1 | Task 1.1

A support agent built on the Claude Agent SDK handles a customer who asks, in one message, about a late delivery, a duplicate charge and a loyalty-points balance. Each concern needs a different lookup tool and none depends on another. Traces show the agent calls one tool, waits for the result, then calls the next, so resolution takes three model round trips before any answer is drafted. Which change MOST directly reduces the latency while keeping the lookups correct?

- A. Add a system prompt line telling the agent to work faster and to skip any lookups it considers unnecessary
- B. Merge the three lookups into one general-purpose tool that accepts a free-text question about the account
- C. Raise the loop's iteration limit so the agent can finish more sequential calls before it has to draft an answer
- D. Have the model request all three lookups in one response, run them, and return the three results together

**Answer:** D

**Why:** Independent subtasks can go out as several tool calls in one turn. The results return together, so three round trips become one. A merged generic tool hurts tool selection, and an iteration limit or a speed instruction does not change the number of round trips.

**Decode:** 'None depends on another' plus 'one at a time' is the cue for parallel tool calls in a single turn. The merged tool is the tempting 'simplify' answer; the guide prefers purpose-specific tools.

### B02 | Domain 1 | Task 1.2, 1.3

In a multi-agent research system, the coordinator sends the synthesis subagent the instruction 'Synthesize the findings on battery recycling economics.' The synthesis output is generic and cites nothing, although the web-search and document-analysis subagents each returned detailed findings with source URLs to the coordinator earlier in the same run. What is the MOST likely cause?

- A. The coordinator should have resumed the search subagent's session rather than spawning a separate synthesis subagent
- B. Subagents do not inherit the coordinator's conversation, and the synthesis prompt never included the earlier findings
- C. The synthesis subagent needs its own web-search tools so that it can locate and verify the original sources itself
- D. The synthesis subagent's system prompt lacks an explicit instruction to be thorough and to cite every source it uses

**Answer:** B

**Why:** Subagents have isolated context. Whatever the synthesis agent needs (the complete findings, with content and source metadata kept apart) has to be in its prompt. Giving it search tools breaks role separation and repeats work.

**Decode:** 'Returned to the coordinator earlier' is the tell: the data exists but was not passed. When a subagent's output is thin, check what it was given before blaming its prompt.

### B03 | Domain 1 | Task 1.4, 1.5

A retailer's support agent may issue refunds through a process_refund tool. Company policy says refunds above $500 need a manager. The system prompt states this rule in capital letters, with two examples, yet an audit finds four refunds above $500 issued by the agent last month. The team needs the rule to hold every time. Which approach should they take?

- A. Add a hook that intercepts process_refund calls above $500, blocks them and routes the case to human escalation
- B. Remove process_refund from the agent entirely and have human staff issue every refund, whatever the amount
- C. Add more few-shot examples of large refund requests being escalated, and repeat the rule at the end of the prompt
- D. Have the agent state its confidence before each refund and proceed only when it reports high confidence

**Answer:** A

**Why:** A prompt gives probabilistic compliance. A hook on the outgoing tool call gives a deterministic guarantee and still lets the agent handle the small refunds. Removing the tool throws away the legitimate cases.

**Decode:** 'Needs to hold every time' means code, not prompt. Removing the tool is more control than the problem needs.

### B04 | Domain 1 | Task 1.6

A team asks an agent to add meaningful test coverage to a 400-file legacy billing system that nobody on the team fully understands. Their first attempt used a fixed pipeline: list all files, generate tests for each in alphabetical order, then run them. After a day it has produced hundreds of shallow tests for utility files and has not reached the invoice-calculation code, which depends on modules the pipeline has not looked at yet. Which redesign BEST fits the task?

- A. Split the 400 files into four equal groups and run four copies of the same fixed pipeline in parallel to finish faster
- B. Have the agent map the codebase first, find the high-impact areas, and follow a prioritized plan it revises as it learns
- C. Keep the fixed pipeline but order the files by size, largest first, so that the important files are reached sooner
- D. Run the pipeline through the Message Batches API so the whole codebase is covered overnight at half the cost

**Answer:** B

**Why:** Open-ended work in an unknown codebase calls for adaptive decomposition: subtasks come from what each step finds. A fixed order, however sorted or parallelized, still ignores what is discovered along the way.

**Decode:** 'Nobody fully understands' and 'depends on modules not looked at yet' mean the path is unknown. Known path, chain. Unknown path, adapt.

### B05 | Domain 1 | Task 1.7

A developer spent yesterday in a named Claude Code session analyzing a payments module. Overnight, a teammate merged a refactor that renamed and moved about a third of the files the session had read. The developer wants to continue the analysis this morning with reliable results. Which approach is BEST?

- A. Resume yesterday's session and raise the context limit so that both the old and the new file contents fit
- B. Resume yesterday's session with --resume and continue, since that session already holds the complete analysis
- C. Fork yesterday's session so that the stale analysis and a fresh analysis can proceed side by side and be compared
- D. Start a new session with a structured summary of yesterday's conclusions, and re-analyze the files that changed

**Answer:** D

**Why:** When a large share of the earlier tool results are stale, a fresh session with an injected summary is more reliable than resuming, and only the changed files need re-analysis. Resuming is right when the prior context is still mostly valid.

**Decode:** 'About a third of the files renamed and moved' means stale tool results. Had it been a couple of files, the answer would be resume and tell the agent what changed.

### B06 | Domain 2 | Task 2.3

An extraction pipeline calls Claude with three tools defined: extract_invoice, extract_receipt and extract_contract. The document type is not known in advance. About 6% of the time the model replies with a paragraph describing the document instead of calling a tool, and the downstream parser fails. Which change fixes this with the LEAST loss of flexibility?

- A. Set tool_choice to force extract_invoice, since invoices are the most common document
- B. Lower max_tokens so the model has no room to write a paragraph
- C. Set tool_choice to any, so the model must call one of the tools but still chooses which
- D. Leave tool_choice on auto and add 'always call a tool' to the system prompt

**Answer:** C

**Why:** any guarantees a tool call and leaves the choice of tool to the model, which is what an unknown document type needs. Forcing one tool is wrong for the other two types; auto with a prompt line is still probabilistic.

**Decode:** 'Type not known in advance' rules out forcing a named tool. 'Parser fails on text' rules out auto. That leaves any.

**Today:** Claude Opus 5.5, Sonnet 5.5 and Fable 5.x reject tool_choice any and forced tool with a 400 error (Opus 5 and Haiku 5.5 accept them). The exam follows the guide.

### B07 | Domain 2 | Task 2.4

A platform team wants every engineer who clones the repository to get the same GitHub MCP server in Claude Code. Each engineer has a personal access token, and the security team will not allow tokens in version control. One engineer also wants to try an experimental database server that the rest of the team should not see. Which configuration meets all three requirements?

- A. The GitHub server in the root CLAUDE.md, with its token pulled in from a local, untracked file through @import
- B. GitHub server in the project's .mcp.json using ${GITHUB_TOKEN}; the experimental one in that engineer's ~/.claude.json
- C. Both servers in each engineer's ~/.claude.json, with setup instructions and a token request form in the team wiki
- D. Both servers in the project's .mcp.json, with the file added to .gitignore so that each person's tokens stay local

**Answer:** B

**Why:** Shared tooling is project scope (.mcp.json, committed); secrets stay out of git through environment variable expansion; personal or experimental servers are user scope (~/.claude.json). Ignoring .mcp.json in git means nobody gets it on clone.

**Decode:** Three requirements, three mechanisms: shared = project scope, secret = ${VAR}, personal = user scope. CLAUDE.md holds instructions, not server definitions.

### B08 | Domain 2 | Task 2.1

A developer-productivity agent has two tools, search_code and search_docs, each described in one line as 'Searches for relevant information.' Logs show the agent picks between them almost at random, and it often uses built-in Grep where search_code would return better results. What should the team do FIRST?

- A. Add a routing classifier in front of the agent that decides, for each request, which of the two search tools should handle it
- B. Add ten few-shot examples of correct tool selection to the system prompt, covering both tools and the built-in Grep
- C. Rewrite both descriptions to say what each searches, the input format, examples, and when to prefer it over the other or Grep
- D. Combine the two tools into one search tool with a 'target' parameter, so the agent only ever has a single choice to make

**Answer:** C

**Why:** Tool descriptions are the main signal the model uses to select a tool. Fixing them is the root-cause, low-effort first step, and good descriptions are also what stops the fallback to built-in tools.

**Decode:** 'FIRST' asks for the proportionate step. A classifier is over-engineering, consolidation is a bigger change, few-shot examples add overhead around bad descriptions.

### B09 | Domain 2 | Task 2.2 | Choose 2

An MCP tool that looks up shipments returns the text 'Operation failed' whether the carrier API timed out, the tracking number was malformed, or the caller lacked permission for that account. The agent retries every failure three times and then tells the customer nothing was found. Which redesign BEST enables correct recovery? (Choose 2)

- A. Report a successful lookup that finds no shipment as an empty result, distinct from a failed call
- B. Return the failure with isError set, an errorCategory and an isRetryable flag, plus a readable description
- C. Return an empty result for every failure so that the customer conversation is never interrupted
- D. Raise the retry count to five with exponential backoff, applied to every failure whatever its cause

**Answer:** A, B

**Why:** Structured error metadata tells the agent what kind of failure it has and whether a retry can help. A valid empty result has to stay distinguishable from an access failure, or the agent reports 'nothing found' for an outage.

**Decode:** Two things are broken: the agent cannot tell failure types apart, and it confuses failure with 'no data'. The two right answers fix one each.

### B10 | Domain 3 | Task 3.6

A team adds a Claude Code review step to its pull-request pipeline. The job should apply the repository's review standards, must not be able to change files or push, and has to hand its findings to a script that posts inline comments on the pull request. Which configuration BEST meets these needs?

- A. Run claude -p with the repository's CLAUDE.md, read and search tools only, and --output-format json with a --json-schema
- B. Run claude interactively inside the job and pipe the review standards and the diff into it through standard input
- C. Run claude -p with the default tools and ask in the prompt for the findings as a markdown table the script can parse
- D. Put the standards in the lead engineer's ~/.claude/CLAUDE.md on the build machine and run claude -p with text output

**Answer:** A

**Why:** Headless mode needs -p; project standards come from the committed CLAUDE.md; tool restriction keeps a review from writing; schema-validated JSON is what a script can rely on. A markdown table from a prompt is not a contract.

**Decode:** Three needs: standards (project CLAUDE.md), no writes (restricted tools), machine-readable output (JSON plus a schema).

**Today:** --allowedTools pre-approves; --tools or --disallowedTools limits which tools exist in the run. The idea tested (a review job that cannot write) is unchanged.

### B11 | Domain 3 | Task 3.4, 3.5

A developer asks Claude Code to convert legacy date strings into a new format. They describe the rule in two paragraphs of prose. Across several attempts the output handles two-digit years and missing day values differently each time. Which next step is MOST likely to produce consistent results?

- A. Rewrite the prose description so it is longer and more precise about every case, including the two edge cases
- B. Switch to plan mode so that Claude designs the whole transformation before writing any of the code
- C. Give two or three concrete input and output examples, including two-digit years and missing days
- D. Ask Claude to try again five times and keep whichever attempt handles the most dates correctly

**Answer:** C

**Why:** When a prose description is interpreted inconsistently, concrete input and output examples communicate the transformation better than more prose. Plan mode is for scope and architecture, not for an ambiguous rule.

**Decode:** 'Described in prose' plus 'differently each time' is the cue for concrete examples.

### B12 | Domain 3 | Task 3.1, 3.3

A monorepo has Terraform files in more than thirty directories owned by different teams. The infrastructure group wants Claude Code to follow its Terraform naming conventions whenever any of those files is edited, without loading the conventions during unrelated frontend work. Which approach is MOST maintainable?

- A. A Terraform skill that developers invoke before they edit infrastructure files
- B. A section on Terraform conventions in the root CLAUDE.md
- C. A CLAUDE.md file with the conventions in each of the thirty directories
- D. A file in .claude/rules/ whose frontmatter lists a paths glob for the Terraform files

**Answer:** D

**Why:** Path-scoped rules load only when a matching file is worked on, wherever it lives. Thirty CLAUDE.md copies drift apart; the root file loads the conventions for everyone, always; a skill has to be remembered.

**Decode:** 'More than thirty directories' means scattered files: glob-scoped rules. 'Without loading during unrelated work' rules out the root CLAUDE.md.

### B13 | Domain 3 | Task 3.2 | Choose 2

A team has a Claude Code skill that audits a module's dependencies. It reads dozens of files and prints long intermediate notes. Developers complain that after running it, the main session has lost track of what they were doing, and last week the skill deleted a lockfile while 'cleaning up'. Which changes to the skill address both problems? (Choose 2)

- A. Add context: fork to the skill's frontmatter so it runs in an isolated subagent
- B. Add allowed-tools to the frontmatter, limited to the read and search tools the audit needs
- C. Add an argument-hint so developers pass the module name
- D. Move the skill's instructions into the project CLAUDE.md so they are always loaded

**Answer:** A, B

**Why:** context: fork keeps the verbose work out of the main conversation. allowed-tools restricts what the skill can do while it runs, so it cannot delete files. argument-hint only prompts for parameters.

**Decode:** Two complaints, two frontmatter keys. Context pollution is fork; destructive action is allowed-tools.

**Today:** in Claude Code, allowed-tools pre-approves the listed tools and disallowed-tools removes tools. The guide (and the exam) treats allowed-tools as the restriction.

### B14 | Domain 4 | Task 4.3 | Choose 2

A structured-extraction system reads supplier contracts and fills a JSON schema in which renewal_date and governing_law are required strings. Reviewers find that for contracts with no renewal clause the system returns plausible-looking dates, and for governing law it sometimes returns a nearby jurisdiction when the contract names an arbitration body instead. Which schema changes BEST address this? (Choose 2)

- A. Add 'do not guess' to the prompt and keep both fields as required strings so every record stays complete
- B. Give governing_law an enum that includes 'other' with a detail field, and a value for unclear cases
- C. Make renewal_date nullable, so the model can return null when the contract has no renewal clause
- D. Add a regular expression to the schema so that renewal_date must always be a valid calendar date

**Answer:** B, C

**Why:** A required field with no honest empty value pushes the model to fabricate. Nullable fields represent absence; enum values such as 'other' with detail and 'unclear' represent what does not fit. A date pattern only makes the invented date well-formed.

**Decode:** Ask what the model can honestly say when the data is missing or does not fit. The regex is a syntax fix for a semantic problem.

### B15 | Domain 4 | Task 4.5

An engineering group runs two Claude workloads: a security check that must finish before a pull request can merge, and a weekly audit that summarizes 12,000 closed tickets. To cut cost, a manager proposes moving both to the Message Batches API. What should the architect recommend?

- A. Move both, and use custom_id so the pre-merge result can be matched to its pull request
- B. Move both, because batches usually complete well within the 24-hour window
- C. Move neither, because batch requests cannot be matched back to their inputs
- D. Move only the weekly audit to the Batches API and keep the pre-merge check on synchronous calls

**Answer:** D

**Why:** Batches give a 50% saving but may take up to 24 hours with no latency guarantee, so a blocking pre-merge check cannot depend on them. The weekly audit tolerates the wait. custom_id does solve correlation, which is why 'move neither' is wrong.

**Decode:** 'Must finish before merge' is blocking: synchronous. 'Weekly' is latency-tolerant: batch. 'Usually faster' is never a guarantee.

### B16 | Domain 4 | Task 4.1, 4.2

A CI code-review prompt tells Claude to 'flag anything that might be a problem, but be conservative.' Developers now ignore the review, because most comments concern naming preferences and local patterns the team accepts, and the few real bugs get lost. Which revision is MOST likely to restore trust?

- A. Add 'only report findings you are highly confident about' to the prompt, and keep the rest of it unchanged
- B. Run the review three times and keep only the findings that appear in all three runs, to filter out noise
- C. List the categories to report (such as bugs and security issues) and to skip, with a code example per severity
- D. Have the model attach a confidence score to each finding, and hide every finding that scores below 80

**Answer:** C

**Why:** Explicit categorical criteria and examples define the boundary. Vague instructions such as 'be conservative' or 'high confidence' do not reliably improve precision, and requiring agreement across runs suppresses real bugs.

**Decode:** False positives come from an undefined boundary. The fix defines it. Confidence wording and thresholds are the classic wrong answers.

### B17 | Domain 4 | Task 4.6

A team has Claude generate a database migration and then, in the same session, asks it to 'carefully review the migration you just wrote for errors.' The review almost never finds anything, yet two migrations failed in staging this month. Which change is MOST likely to catch such errors before staging?

- A. Ask the same session to review the migration a second time, this time with extended thinking turned on
- B. Generate each migration at a lower temperature so that fewer errors are introduced in the first place
- C. Add 'be critical of your own work and assume there are errors' to the review instruction in the same session
- D. Have a second, independent Claude instance review it, without access to the generating session's reasoning

**Answer:** D

**Why:** A session that generated the code keeps its own reasoning and is less likely to question it. An independent instance without that reasoning catches subtle issues that self-review prompts and extended thinking miss.

**Decode:** 'In the same session' is the flaw the stem plants. The guide: independent reviewer beats self-review, however the self-review is worded.

### B18 | Domain 5 | Task 5.5 | Choose 2

An extraction system processes insurance claims and reports 97% field accuracy overall. Two reviewers currently check a random 5% of all documents. Management wants to send high-confidence extractions straight through and spend the reviewers' time where it matters. Which steps should come BEFORE reducing review? (Choose 2)

- A. Ask the model to rate its overall confidence in each document from 1 to 10 and trust scores of 9 and above
- B. Measure accuracy by document type and by field, in case the overall figure hides a weak segment
- C. Have the model output field-level confidence and calibrate the thresholds against a labeled validation set
- D. Raise the random sample from 5% to 10% of all documents

**Answer:** B, C

**Why:** Routing needs field-level confidence that has been calibrated on labeled data, and the aggregate accuracy has to be broken down by segment before anything is automated. A bigger random sample is still not routing, and uncalibrated self-ratings are unreliable.

**Decode:** Two ideas: calibrate confidence per field, and never trust an aggregate. A bigger random sample is still not routing.

### B19 | Domain 5 | Task 5.2

A customer writes to a support agent: 'I've explained this twice already. Just get me a person.' The underlying problem is a missing replacement part, which the agent's tools can reorder in one step. According to the guide's escalation principles, what should the agent do?

- A. Reorder the part first, since the agent can resolve the issue, and then offer a human if the customer is still unhappy
- B. Run a sentiment check and escalate only if frustration is above the configured threshold
- C. Ask the customer to confirm the order number again before deciding whether to escalate
- D. Hand off to a human now, with a summary of the case, because the customer has explicitly asked for one

**Answer:** D

**Why:** An explicit request for a human is honored immediately, without investigating first. Offering to resolve is right when the customer is frustrated but has not demanded a person. Sentiment is not a reliable trigger.

**Decode:** 'Just get me a person' is explicit. The tempting answer is the efficient one; the guide puts the customer's explicit request first.

### B20 | Domain 5 | Task 5.3

In a research pipeline, the document-analysis subagent cannot open two of nine PDFs because the storage service returns permission errors. It currently returns a normal-looking result that covers seven documents and says nothing about the other two. The final report states its conclusions as if all nine were reviewed. Which behavior should the subagent have instead?

- A. Return the seven analyses plus structured error context on the two failures: type, what was tried, what is missing
- B. Return an empty result for all nine documents, so that the coordinator can tell that something went wrong
- C. Retry the two PDFs until they open, however long that takes, before returning any results to the coordinator
- D. Stop and raise an exception, so that the coordinator terminates the whole research run and starts it again

**Answer:** A

**Why:** Silent suppression is one anti-pattern and killing the workflow is the other. The subagent returns partial results plus structured error context so the coordinator can retry, proceed with a stated coverage gap, or find another route.

**Decode:** Two anti-patterns bracket the right answer: hiding the failure and aborting everything. Partial results with error context is the middle.

## Practice items (43, Learn mode, by objective)

### P01 | Domain 3 | Task 3.6

A nightly job runs 'claude "Generate missing unit tests for src/billing"' on a build server. The job has never completed: the log shows a startup banner and then nothing until the six-hour timeout. Which change addresses the cause?

- A. Set --output-format json so the job produces parseable output
- B. Add --resume so the job continues the previous night's session
- C. Increase the job timeout, since test generation for a large module is slow
- D. Add the -p flag so Claude Code runs non-interactively, prints its result and exits

**Answer:** D

**Why:** Without -p (--print) Claude Code starts an interactive session and waits for input that never comes. The output format matters once the job actually runs.

**Decode:** A hang with no output in automation is the interactive-mode symptom. Fix that before formatting.

### P02 | Domain 3 | Task 3.6

A pull-request review bot built on headless Claude Code posts its findings as comments. When a developer pushes a fix, the bot runs again and posts every finding again, including those already fixed or already discussed, and threads fill with duplicates. Which change BEST fixes this?

- A. Lower the number of findings the schema allows per run so that each pass posts fewer comments
- B. Run the bot only once, when the pull request is first opened, and rely on human reviewers after that
- C. Have the bot delete all of its earlier comments before each run so that only the latest findings remain
- D. Give the new run the earlier findings and have it report only new or still-unresolved issues

**Answer:** D

**Why:** The guide's pattern for re-review is to include prior findings and report only new or unresolved issues. Deleting comments loses the discussion; running once misses the fixes.

**Decode:** Duplicates on re-run: the new run lacks memory of the old one. Pass it in.

### P03 | Domain 3 | Task 3.6 | Choose 2

A team uses headless Claude Code to generate tests in CI. The generated tests compile, but many repeat scenarios the existing suite already covers, and they build their own test data instead of using the team's fixtures. Which changes are MOST likely to improve the output? (Choose 2)

- A. Provide the existing test files as context so covered scenarios are not generated again
- B. Run the generation through the Message Batches API so more tests can be produced
- C. Document the testing standards and the available fixtures in the project's CLAUDE.md
- D. Switch the job to --output-format json so the tests are returned as structured data

**Answer:** A, C

**Why:** Existing tests show what is already covered; CLAUDE.md gives CI-invoked Claude Code the project's testing standards and fixture conventions. Output format and volume do not address duplication or conventions.

**Decode:** Two symptoms: duplicates (show it the existing tests) and wrong conventions (CLAUDE.md).

### P04 | Domain 3 | Task 3.6 | Choose 2

An automated documentation job runs headless Claude Code against a large repository. Twice this quarter a run kept working for hours on an ever-widening set of files before an engineer cancelled it. The team wants runs that cannot continue indefinitely and cannot modify source files. Which configuration fits? (Choose 2)

- A. Run the job with --resume so each night continues where the last one stopped
- B. Add a sentence to the prompt asking Claude to finish quickly and avoid touching source files
- C. Restrict the allowed tools so the run can read source files but write only documentation
- D. Set --max-turns so a run stops after a fixed number of agentic turns

**Answer:** C, D

**Why:** A turn limit bounds the run and a tool restriction bounds what it can do. Both are enforced by the harness. A prompt sentence is a request, not a limit.

**Decode:** 'Cannot' twice in the stem: both answers must be enforced controls, not instructions.

**Today:** --allowedTools pre-approves; --tools or --disallowedTools limits which tools exist in the run.

### P05 | Domain 3 | Task 3.4, 3.5

A developer is using Claude Code to write a data-migration script. A first version works on the sample file, but the developer knows production data has null account IDs, duplicate rows and dates in two formats. They want to reach a correct script in as few rounds as possible. Which approach BEST fits the guide's refinement techniques?

- A. Ask Claude to review its own script for edge cases and fix whatever problems its review turns up
- B. Describe each of the three edge cases in a sentence and ask Claude to make the script more robust against them
- C. Write test cases with inputs and expected outputs for each edge case first, then have Claude iterate on the failures
- D. Run the script against production data and paste each error back to Claude as soon as it appears

**Answer:** C

**Why:** Test-driven iteration: tests with specific inputs and expected outputs for the edge cases, then failures guide each improvement. Prose descriptions of edge cases get interpreted loosely.

**Decode:** Known edge cases plus 'as few rounds as possible' points to tests first with concrete cases.

### P06 | Domain 3 | Task 3.4, 3.5

A developer new to distributed systems asks Claude Code to add a caching layer in front of a pricing service. They do not know what questions they should be asking about invalidation or failure behavior. Before any code is written, which technique from the guide is MOST useful?

- A. Give Claude three input and output examples of cached responses so it can infer the expected behavior
- B. Start in direct execution so that a working version exists quickly, then react to what it does
- C. Ask Claude to implement the most common caching pattern and then refine it after a round of code review
- D. Ask Claude to interview them first, posing the questions that surface the design considerations

**Answer:** D

**Why:** The interview pattern has Claude ask the questions first, which surfaces considerations such as cache invalidation and failure modes in a domain the developer does not know.

**Decode:** 'Do not know what questions to ask' is the interview pattern, word for word.

### P07 | Domain 3 | Task 3.4, 3.5

After a first pass, a developer finds four problems in Claude Code's output. Two are unrelated typos in different files. The other two interact: fixing the retry logic changes how the timeout must be handled. How should the developer feed these back?

- A. Send the two interacting problems together in one detailed message; fix the unrelated ones one at a time
- B. Start a new session for each of the four problems so that the fixes cannot interfere with each other
- C. Send all four problems in one short list and let Claude decide the order in which to fix them
- D. Send each of the four problems as its own message, one at a time, in the order they were found

**Answer:** A

**Why:** Interacting issues belong in one detailed message so they are solved together. Independent issues are fixed in sequence.

**Decode:** The stem tells you which problems interact. Interacting: together. Independent: one after another.

### P08 | Domain 3 | Task 3.4, 3.5

A team must choose between three ways of integrating a payment provider. Each needs different infrastructure, and the change will touch the API layer, two services and the deployment configuration. A developer plans to ask Claude Code to 'just start with the simplest one and adjust.' What should they do instead?

- A. Create a skill that implements each integration approach, and run all three
- B. Write the decision into CLAUDE.md so Claude Code follows it during implementation
- C. Use direct execution on one service first, then extend the same approach to the others
- D. Use plan mode to explore the codebase and compare the approaches before any file is changed

**Answer:** D

**Why:** Several valid approaches, architectural consequences and multi-file changes are exactly when plan mode pays: explore and design safely first, avoid rework.

**Decode:** 'Three ways', 'different infrastructure', 'touches several layers': plan mode.

### P09 | Domain 3 | Task 3.1, 3.3

Two engineers run the same Claude Code prompt in the same repository and get differently formatted commit messages. One of them wrote the team's commit conventions months ago and assumed everyone had them. Which step BEST diagnoses the difference?

- A. Ask each session to restate the commit conventions it knows
- B. Run /memory in each session to see which memory files are loaded
- C. Compare the two engineers' Claude Code versions
- D. Delete both engineers' ~/.claude folders and start again

**Answer:** B

**Why:** /memory shows which memory files each session loaded. The likely finding is that the conventions sit in one engineer's user-level CLAUDE.md, which teammates never receive.

**Decode:** 'Assumed everyone had them' hints at user-level config. /memory is the diagnostic the guide names.

**Today:** /memory lists and opens memory files, and /context all shows which ones actually loaded.

### P10 | Domain 3 | Task 3.1, 3.3 | Choose 2

A repository's root CLAUDE.md has grown to 900 lines covering testing, API conventions, deployment and security. Each package also needs a different subset of shared standards files. The team wants this easier to maintain. Which changes fit the guide? (Choose 2)

- A. Split the content into topic files under .claude/rules/
- B. Move the whole file to each engineer's ~/.claude/CLAUDE.md so it loads in every project
- C. Convert every section into a separate slash command
- D. Have each package's CLAUDE.md use @import for the standards files that apply to it

**Answer:** A, D

**Why:** .claude/rules/ replaces one monolithic file with topic files, and @import lets each package pull in only its standards. User-level memory is not shared, and commands are invoked, not always loaded.

**Decode:** Modularity has two tools in the guide: rules folder and @import.

### P11 | Domain 3 | Task 3.2

A team wants a /release-notes command available to every developer as soon as they pull the repository. One developer also wants a personal variation with a different output format that should not affect anyone else. Where do these go?

- A. Team command in the repository's .claude/commands/; personal variant in the developer's ~/.claude under another name
- B. The team command in the root CLAUDE.md, and the personal variation in the developer's ~/.claude/CLAUDE.md
- C. Both in ~/.claude/commands/ on each developer's machine, installed and kept current by a setup script
- D. Both in the repository's .claude/commands/, with the personal one prefixed by the developer's initials

**Answer:** A

**Why:** Project-scoped commands are version-controlled and arrive on clone or pull. Personal variants live in the user's own directory under a different name so teammates are unaffected.

**Decode:** Shared on pull = project scope. Personal = user scope. CLAUDE.md never defines commands.

### P12 | Domain 2 | Task 2.3

A document pipeline has two tools: extract_metadata, which reads a document's title, author and date, and enrich_record, which looks up related records using that metadata. In about one run in ten the model calls enrich_record first with guessed metadata. The team needs extract_metadata to run first on every document. Which design does this?

- A. Force extract_metadata on the first request, then let enrich_record run in a follow-up turn with the real metadata
- B. Combine both steps into a single tool that extracts and enriches, so the order can never be wrong
- C. Set tool_choice to any on the first request, so that a tool call is guaranteed before anything else happens
- D. Describe the required order in both tool descriptions and repeat it at the top of the system prompt

**Answer:** A

**Why:** Forced tool selection guarantees that a specific tool runs first; the dependent step follows in a later turn with real data. any guarantees a call but not which tool. Descriptions and prompts are probabilistic.

**Decode:** 'Run first on every document' means force the named tool; any is the near-miss.

**Today:** Claude Opus 5.5, Sonnet 5.5 and Fable 5.x reject tool_choice any and forced tool with a 400 error (Opus 5 and Haiku 5.5 accept them). The exam follows the guide.

### P13 | Domain 2 | Task 2.3

An agent that answers billing questions sometimes needs to look up an invoice and sometimes can answer from the conversation alone. A developer set tool_choice to any 'to make it reliable.' Users now report that simple follow-up questions such as 'thanks, and what does that fee mean?' trigger pointless invoice lookups. What is the BEST correction?

- A. Keep any and add a no_op tool for questions that need no lookup
- B. Keep any and tell the model in the system prompt to ignore the tool result when it is not needed
- C. Force the lookup_invoice tool so the behavior is at least consistent
- D. Return tool_choice to auto, so the model calls a tool only when the question needs one

**Answer:** D

**Why:** any requires a tool call on every turn, which is wrong when plain answers are legitimate. auto lets the model decide. A no-op tool is a workaround for a setting that should not have been chosen.

**Decode:** The reverse of the usual trap: here a guaranteed tool call IS the bug. Match the setting to whether text answers are acceptable.

**Today:** Claude Opus 5.5, Sonnet 5.5 and Fable 5.x reject tool_choice any and forced tool with a 400 error (Opus 5 and Haiku 5.5 accept them). The exam follows the guide.

### P14 | Domain 2 | Task 2.3

In a research system the synthesis subagent was given the full tool set 'for flexibility': web search, document loading, fact verification and report formatting. It now runs its own web searches mid-synthesis, duplicating the search subagent's work and producing findings the coordinator never saw. Which redesign is BEST?

- A. Limit synthesis to its role's tools plus a narrow verify_fact tool, and route new research through the coordinator
- B. Keep the full tool set for flexibility and add a system prompt rule forbidding web searches during synthesis
- C. Remove the search subagent, since the synthesis subagent can now run whatever searches it needs for itself
- D. Give every subagent the full tool set, so that none of them has to depend on another to finish its work

**Answer:** A

**Why:** Agents given out-of-role tools misuse them. Scoped tool sets per role, plus a constrained cross-role tool for the high-frequency need, keep the coordinator in control of research.

**Decode:** 'For flexibility' is the planted flaw. Least privilege per role, with one narrow exception for the frequent case.

### P15 | Domain 2 | Task 2.4

A developer adds a team MCP server to the repository's .mcp.json. On their machine Claude Code lists the server's tools. A teammate pulls the change and the server fails to connect. The configuration contains the line "Authorization": "Bearer ${TRACKER_TOKEN}". What is the MOST likely cause on the teammate's machine?

- A. The TRACKER_TOKEN environment variable is not set there, so the expansion has no value to supply
- B. MCP tools are discovered only when a tool is first called, so nothing is wrong yet
- C. The server must also be added to the teammate's ~/.claude.json before the project configuration takes effect
- D. Project-scoped servers are available only to the person who added them

**Answer:** A

**Why:** ${VAR} expansion keeps the token out of git, which means each person supplies it through their own environment. Project scope is shared by design, and tools are discovered at connection time.

**Decode:** The config travelled; the secret did not, on purpose. Scope, expansion and discovery are the ideas tested.

### P16 | Domain 2 | Task 2.4

An agent answers questions about a company's internal documentation through an MCP server with a search_docs tool. Before most answers it makes four or five exploratory searches just to learn which documentation sections exist. Which change BEST reduces these calls?

- A. Expose the documentation hierarchy as an MCP resource, so the agent can see what exists without searching
- B. Tell the agent in the system prompt to search at most twice per question and then answer with what it has
- C. Add a second tool, list_all_docs, that returns the full text of every document so the agent can read them all
- D. Cache the results of the exploratory searches for 24 hours so that repeated searches return instantly

**Answer:** A

**Why:** MCP resources expose content catalogs such as documentation hierarchies so the agent knows what is available without exploratory tool calls.

**Decode:** 'Just to learn what exists' is the resource cue: a catalog, not an action.

### P17 | Domain 2 | Task 2.4

A team wants Claude Code to read and update tickets in a widely used issue tracker. One engineer proposes writing a custom MCP server so the team controls every detail. The team has no unusual workflow in the tracker. What does the guide recommend?

- A. Write the custom server but expose only resources, not tools, so that it cannot change tickets by mistake
- B. Skip MCP and have Claude Code call the tracker's REST API directly through Bash with a stored token
- C. Write the custom server, since community servers cannot be configured at project scope in Claude Code
- D. Use an existing community MCP server for the tracker; keep custom servers for team-specific workflows

**Answer:** D

**Why:** Prefer existing community servers for standard integrations; build custom ones only where the workflow is specific to the team.

**Decode:** 'No unusual workflow' removes the only reason to build.

### P18 | Domain 2 | Task 2.5

An agent has to find every place a deprecated function, calculateLegacyTax, is called in a large codebase where many modules re-export it under other names through wrapper files. Its first attempt read forty files in full and ran out of context before finishing. Which approach BEST fits the guide?

- A. Use Glob to list every source file in the repository, then Read them in batches of ten until all are covered
- B. Grep for the function and the wrapper modules, list the names each wrapper exports, then search for each name
- C. Use Bash to concatenate the whole repository into one file, then Read that file in a single step
- D. Use Read on the main entry point and follow every import from there until all of the files are covered

**Answer:** B

**Why:** Grep searches contents, so it finds definitions, callers and re-exports. For wrappers the guide's method is to list the exported names and then search for each. Reading everything exhausts the context.

**Decode:** Content search = Grep; names of files = Glob. 'Re-export under other names' is the wrapper-module pattern.

**Today:** Claude Code on macOS and Linux searches with grep and find through Bash rather than separate Grep and Glob tools. The method is the same.

### P19 | Domain 2 | Task 2.5

Claude Code tries to use Edit to change a configuration value, and the edit fails because the text it is matching appears in three places in the file. What is the documented fallback?

- A. Use Grep to change all three occurrences at once
- B. Read the file and Write the full corrected contents
- C. Retry Edit with the same match text until it succeeds
- D. Use Glob to locate a different copy of the file to edit

**Answer:** B

**Why:** Edit needs a unique text match. When the match is not unique, fall back to Read plus Write.

**Decode:** Short and factual. Edit = unique match; otherwise Read then Write.

**Today:** Claude Code fixes a non-unique Edit match with a longer unique string or replace_all. The guide answer is Read plus Write.

### P20 | Domain 2 | Task 2.1

A research system has a tool named analyze_content and another named analyze_document, written by different teams. The agent often sends web results to analyze_document and PDFs to analyze_content. Both descriptions are detailed and accurate. Which change is MOST likely to fix the misrouting?

- A. Rename the tools so each name says what it handles, and state in each description when to use it rather than the other
- B. Merge them into a single analyze tool with a content-type parameter that the agent must fill in on every call
- C. Add the word IMPORTANT and a warning about misuse to both descriptions, since the descriptions are already accurate
- D. Set tool_choice to any so that one of the two analysis tools is always called for every piece of content

**Answer:** A

**Why:** Overlapping names cause misrouting even with good descriptions. Renaming to remove the overlap and stating the boundary between similar tools is the guide's fix.

**Decode:** 'Both descriptions are detailed' removes the usual answer. The stem leaves the names as the problem.

### P21 | Domain 2 | Task 2.2

A refund tool rejects a request because the order is outside the 30-day return window. It returns isError with the message 'Request failed.' The agent retries four times, then apologizes for a 'system problem.' Which response from the tool would lead to the right behavior?

- A. A transient error marked retryable, so the agent keeps trying until the request goes through
- B. A structured business error marked not retryable, with an explanation the agent can give the customer
- C. The same message plus a longer timeout, in case the first check was too fast
- D. A successful empty result, so the agent moves on without an error

**Answer:** B

**Why:** A policy violation is a business error: not retryable, with a customer-friendly explanation. Marking it transient wastes retries; returning success hides the reason.

**Decode:** Outside the return window is a rule, not an outage. Category and retryability have to say so.

### P22 | Domain 1 | Task 1.1

A developer writes their own agent loop against the Claude API. When the model returns two tool_use blocks in one response, the code runs the first tool, sends its result back alone, and waits for the model to ask for the second again. Over a session the model stops requesting tools together at all. Which correction follows Anthropic's guidance?

- A. Run both tools and return both tool_result blocks in one user message, each matched to its call by tool_use_id
- B. Send the two results back in two consecutive user messages, in the same order in which the calls appeared
- C. Reject responses with more than one tool_use block and ask the model to call one tool at a time instead
- D. Set tool_choice to any so that the model is required to call tools on every turn of the conversation

**Answer:** A

**Why:** Every tool_use block gets a tool_result, and all of them return together in the next user message. Splitting them breaks the pattern and discourages further parallel calls. (Anthropic docs, Parallel tool use.)

**Decode:** One turn out, one message back.

### P23 | Domain 1 | Task 1.1

An agent loop written by a contractor ends when the assistant's text contains 'Is there anything else' or after eight iterations, whichever comes first. In production some conversations end while a tool call is still pending, and some long investigations are cut off. Which change is correct?

- A. Add more closing phrases to the list of end signals and raise the iteration cap from eight to twenty
- B. End the loop as soon as the assistant returns any text content, since text means it has finished
- C. Ask a second model to judge after every turn whether the task is complete, and stop when it says so
- D. Continue while stop_reason is tool_use, appending each tool result, and end when stop_reason is end_turn

**Answer:** D

**Why:** The API's stop_reason is the control signal. Text matching and arbitrary iteration caps as the main stopping rule are the anti-patterns the guide names.

**Decode:** Both bugs in the stem are named anti-patterns. The answer is the plain loop.

### P24 | Domain 1 | Task 1.2, 1.3

A coordinator prompt tells its web-research subagent: 'Step 1: search for the company name. Step 2: open the first three results. Step 3: extract revenue figures. Step 4: return them.' For private companies and for firms that report under a parent, the subagent returns nothing useful, though the information is findable by other routes. Which revision BEST fixes this while keeping the coordinator in control?

- A. Replace the research subagent with a single search tool that the coordinator calls itself, step by step
- B. Let the research subagent call the document-analysis subagent directly whenever the scripted steps fail
- C. Add steps 5 through 9 to the script, covering private companies, subsidiaries and the other special cases found
- D. Give the goal and quality criteria (latest revenue, source, date), let it choose its route, results via the coordinator

**Answer:** D

**Why:** Goal-oriented delegation lets the subagent adapt; control comes from hub-and-spoke routing, not from scripting steps. More scripted branches never cover every case, and peer-to-peer calls remove the coordinator's visibility.

**Decode:** More scripted steps feel like more control. The guide's answer is goals plus hub-and-spoke routing: control with adaptability.

### P25 | Domain 1 | Task 1.2, 1.3

A newly built coordinator is supposed to delegate to three subagents defined with AgentDefinition, but it answers every request itself and never spawns one. The subagent definitions are valid and their descriptions are clear. What should the developer check FIRST?

- A. Whether the subagents share the coordinator's conversation history
- B. Whether fork_session is enabled for the coordinator
- C. Whether each subagent's allowedTools includes Task
- D. Whether the coordinator's allowedTools includes Task

**Answer:** D

**Why:** Subagents are spawned through the Task tool, so the coordinator needs 'Task' in its allowedTools. The subagents themselves do not.

**Decode:** 'Never spawns' is a wiring problem on the coordinator's side.

**Today:** the Agent SDK tool is named Agent (it shows as Task in the init tool list). The exam uses the guide name, Task.

### P26 | Domain 1 | Task 1.2, 1.3

A coordinator in a research system always runs its full pipeline of search, document analysis, fact checking and synthesis, even for a question such as 'What year was the company founded?' Simple queries take two minutes. Which change to the coordinator is BEST?

- A. Give the synthesis subagent a time limit so that simple queries are forced to finish faster
- B. Run all four subagents in parallel for every query, so that even the full pipeline finishes much sooner
- C. Have it choose which subagents to invoke from the complexity of the query, instead of always running all four
- D. Move the pipeline to the Message Batches API, which reduces the cost of running the full pipeline each time

**Answer:** C

**Why:** The coordinator's job includes selecting subagents dynamically by query complexity. Parallelism speeds up the full pipeline but still runs work the query does not need.

**Decode:** 'Always runs the full pipeline' is the flaw. The fix is selection, not speed.

### P27 | Domain 1 | Task 1.2, 1.3

A research report on 'the effects of remote work' covers only productivity. The coordinator's log shows it created three subtasks: productivity metrics, output per hour, and meeting efficiency. Each subagent completed its subtask well. Where is the fault, and what fixes it?

- A. In the document-analysis subagent's tool descriptions, which need more detail about the topics to cover
- B. In the coordinator's decomposition, which was too narrow; check coverage and re-delegate the gaps
- C. In the search subagent, which should have widened its queries beyond the three subtasks it was assigned
- D. In the synthesis subagent, which should have noticed the missing areas and filled the gaps itself

**Answer:** B

**Why:** The subagents did what they were asked. Overly narrow decomposition by the coordinator leaves gaps on broad topics; iterative refinement means evaluating coverage and re-delegating.

**Decode:** Same shape as the guide's sample question 7. 'Each subagent completed its subtask well' moves the blame upstream.

### P28 | Domain 1 | Task 1.4, 1.5

A bank's assistant must verify a customer's identity before any transfer. The verification step is described first in the system prompt and the transfer tool's description says 'only after verification.' In testing with 2,000 conversations, the assistant skipped verification 9 times. Which design should the architect require?

- A. A weekly audit of transcripts to find any unverified transfers and reverse them after the fact
- B. A programmatic prerequisite that blocks the transfer tool until verification has returned a verified customer ID
- C. Few-shot examples of correct verification, added until the failure rate reaches zero in testing
- D. A stronger system prompt that repeats the verification rule at both the top and the bottom of the instructions

**Answer:** B

**Why:** For identity checks before financial operations, prompt-based ordering has a nonzero failure rate. Only a programmatic gate gives deterministic compliance.

**Decode:** 9 in 2,000 is the 'nonzero failure rate' the guide warns about. Money plus identity = gate.

### P29 | Domain 1 | Task 1.4, 1.5

Different MCP tools used by a support agent return dates as Unix timestamps, ISO 8601 strings and US-format text, and return status as numeric codes in one system and words in another. The agent sometimes compares dates incorrectly. Where should this be fixed?

- A. In a PostToolUse hook that normalizes the formats before the model sees each result
- B. In the system prompt, with a table explaining each tool's formats
- C. In each customer-facing answer, by asking the model to double-check its date arithmetic
- D. By replacing all the tools with a single tool that returns everything

**Answer:** A

**Why:** PostToolUse hooks transform tool results before the model sees them, which makes normalization deterministic instead of leaving it to the model's reading of a table.

**Decode:** Heterogeneous formats from several tools is the guide's own PostToolUse example.

### P30 | Domain 1 | Task 1.7

An engineer has completed a long analysis of a service's performance problems in Claude Code and now wants to try two different remedies, a caching layer and a query rewrite, each explored in depth, without the work on one influencing the other. Both should start from the completed analysis. Which mechanism fits?

- A. --resume, to continue the same session for one remedy and then again for the other
- B. Two new sessions, each started with a one-line description of the performance problem
- C. /compact before each remedy, so that each exploration starts with a condensed context
- D. fork_session, to create two independent branches from the shared analysis baseline

**Answer:** D

**Why:** fork_session creates independent branches from a shared baseline, which is what comparing divergent approaches needs. Resuming one session mixes the two explorations.

**Decode:** 'Both start from the same analysis' and 'without influencing the other' are the two halves of forking.

### P31 | Domain 4 | Task 4.1, 4.2

An extraction prompt has four paragraphs of careful instructions for pulling dosage information from clinical notes. Output is still inconsistent: 'two tabs twice daily' is sometimes captured as a total, sometimes per dose, and sometimes left empty. Which change is MOST effective?

- A. Lower the temperature to zero so that the same note always produces exactly the same extracted output
- B. Add a fifth paragraph of instructions that covers informal dosage phrasing such as 'two tabs twice daily'
- C. Ask the model to explain its reasoning about each dosage phrase before it writes the extracted values
- D. Add two to four targeted examples of the ambiguous phrasings, including one where the field is correctly left empty

**Answer:** D

**Why:** Few-shot examples are the most effective technique when detailed instructions still produce inconsistent output, and they should target the ambiguous cases, including a correct handling of missing data.

**Decode:** 'Careful instructions' and 'still inconsistent' means prose has run out. Examples next.

### P32 | Domain 4 | Task 4.3

An invoice-extraction tool uses a strict JSON schema, and every response parses. Finance still finds invoices where the extracted line items do not add up to the extracted total, and some where the purchase-order number landed in the invoice-number field. Which statement is correct, and what follows?

- A. A strict schema guarantees correct values, so the errors must be in the source invoices themselves; flag those suppliers
- B. Schemas stop syntax errors, not semantic ones; add checks such as line items against the total, and retry with the error
- C. Tool use is the wrong mechanism for this; prompt for JSON inside a code block and parse that instead
- D. The schema needs more required fields and tighter types, so that the model is forced to be accurate on every invoice

**Answer:** B

**Why:** Tool use with a JSON schema is the most reliable route to well-formed output, but it cannot check meaning. Semantic validation and an error-specific retry cover what the schema cannot.

**Decode:** 'Every response parses' and 'values are wrong' separates syntax from semantics.

### P33 | Domain 4 | Task 4.4

A pipeline validates each extraction and, on failure, re-sends the document with the validation error. This fixed most date-format failures. For one field, the supplier's tax ID, retries almost never succeed, and review shows the ID is simply absent from many of the documents. What should the team conclude?

- A. Retries cannot recover information the source lacks; make the field nullable and stop retrying that failure
- B. The retry prompt is too weak; add stronger wording about how important the supplier's tax ID is to finance
- C. Three retries are not enough for this field; raise the limit to ten and keep the rest of the loop as it is
- D. The validation rule for the tax ID should be removed so that the pipeline stops failing on these documents

**Answer:** A

**Why:** Validation retries work for format and structural errors. When the data is absent from the document, a retry only invites fabrication. The schema should allow null.

**Decode:** The stem says the data is absent. No prompt strength or retry count creates data.

### P34 | Domain 4 | Task 4.5

A nightly batch of 8,000 document summaries returns with 240 failures: some requests exceeded the context limit, others hit transient errors. The team's current practice is to resubmit the whole batch. Which practice is better?

- A. Switch the whole job to synchronous calls, so that failures appear immediately and can be retried
- B. Halve the batch size for all future runs, so that each batch is smaller and less likely to fail
- C. Resubmit the whole batch during a quieter hour, when transient errors are less likely to happen
- D. Use custom_id to find the failed items, resubmit only those, and split the over-long ones into chunks first

**Answer:** D

**Why:** custom_id ties each result to its request, so only the failures need resubmitting, with oversized items chunked first.

**Decode:** 240 of 8,000 failed. The answer handles the 240.

### P35 | Domain 4 | Task 4.5

A team must deliver processed results within 30 hours of receiving each document, and wants the Batches API discount. Batch processing can take up to 24 hours. How should they schedule submissions?

- A. Submit each document as its own batch the moment it arrives, so no document ever waits to be submitted
- B. Submit once a week to get the most out of the discount, and prioritize documents that are close to the limit
- C. Submit in windows of a few hours, so the wait to submit plus up to 24 hours of processing stays within 30 hours
- D. Submit one batch per day at midnight, which keeps the schedule simple and still uses the 24-hour window

**Answer:** C

**Why:** The submission window comes from the SLA: 30 hours minus up to 24 of processing leaves a few hours of slack, so windows of about four hours work. A daily batch could make a document wait nearly 24 hours before a 24-hour run.

**Decode:** SLA arithmetic: 30 minus 24. The guide uses these exact numbers.

### P36 | Domain 4 | Task 4.6

A single prompt reviews a 14-file pull request. Feedback on the first files is detailed, later files get one line each, and two comments contradict each other about the same interface. Which restructuring addresses the cause?

- A. Ask the authors to split every pull request into changes of at most three files before review starts
- B. Run the single prompt three times and keep only the findings that all three runs have in common
- C. Use a larger model with a longer context window, keeping the same single prompt for the whole pull request
- D. Review each file in its own pass for local issues, then run a separate pass for cross-file integration

**Answer:** D

**Why:** Attention dilution across many files is the cause. Per-file passes plus a cross-file pass target it. A bigger window does not improve attention, and consensus across runs hides real findings.

**Decode:** Uneven depth plus contradictions = dilution. Split by file, then integrate.

### P37 | Domain 5 | Task 5.4 | Choose 2

Three hours into exploring a large codebase, an agent that had correctly identified the specific classes handling refunds begins answering new questions with general statements about 'how refund systems are typically structured.' The team wants later answers to stay grounded in what was actually found. Which practices help? (Choose 2)

- A. Raise max_tokens so that answers can be longer and include more of the specific details that were found
- B. Delegate verbose exploration to subagents that return summaries, keeping the main context for coordination
- C. Paste the full contents of the refund classes back into the conversation every few turns as a reminder
- D. Have the agent record key findings in a scratchpad file and consult it when answering

**Answer:** B, D

**Why:** Falling back to 'typical patterns' is the sign of context degradation. Scratchpad files persist findings and subagents keep verbose discovery out of the main context. Re-pasting files makes the context problem worse.

**Decode:** 'Typically structured' is the guide's own symptom of a degraded long session.

### P38 | Domain 5 | Task 5.4

A multi-agent code-migration run fails after six hours when a server restarts. Restarting from the beginning would repeat most of the work. Which design would have allowed a reliable resume?

- A. Each agent exports its state to a known location, and the coordinator loads a manifest of it on restart
- B. The coordinator keeps the entire run in one very long conversation, so nothing it has learned is ever dropped
- C. The coordinator asks each agent to remember its progress and to report it whenever the coordinator asks
- D. Each agent prints detailed progress to the console as it works, so an operator can see where it stopped

**Answer:** A

**Why:** Crash recovery depends on persisted structured state and a manifest the coordinator loads on resume. Anything held only in a conversation is lost with the process.

**Decode:** Crash recovery = state on disk plus a manifest.

### P39 | Domain 5 | Task 5.1 | Choose 2

A support agent's order-lookup tool returns 43 fields per order. After several lookups in one conversation, the agent starts confusing the refund amount it promised earlier with figures from later orders. Which changes BEST address this? (Choose 2)

- A. Summarize the whole conversation into two sentences after every turn to keep the context short
- B. Trim each tool result to the fields that matter before it enters the conversation
- C. Keep amounts, dates, order numbers and promises in a case facts block outside the summarized history
- D. Ask the customer to confirm the refund amount again at each step, so the agent always has it fresh

**Answer:** B, C

**Why:** Tool results accumulate and cost context out of proportion to their relevance, and summaries flatten exact figures. Trim results, and keep transactional facts in a persistent block.

**Decode:** Two causes in the stem: bulky tool output and lost exact numbers. One answer each.

### P40 | Domain 5 | Task 5.2

A customer asks a support agent to match a competitor's lower price. The company's policy document covers price adjustments only for the company's own website and does not mention competitors. The agent has a tool that can apply discounts. What should it do?

- A. Apply the discount, because the policy does not prohibit it
- B. Refuse, because the policy does not allow it
- C. Ask the model to estimate how likely it is that a manager would approve, and act on that
- D. Escalate, because the policy is silent on this request

**Answer:** D

**Why:** A policy gap is a valid escalation trigger. The agent neither invents permission nor invents a prohibition where the policy says nothing.

**Decode:** 'Does not mention' is the policy gap. The guide uses competitor price matching as its example.

### P41 | Domain 5 | Task 5.2

A support agent searches for a customer by name and gets three accounts with the same name in different cities. The customer has mentioned a recent order but not a city. What should the agent do next?

- A. Pick the account with the most recent order, since the customer mentioned one
- B. Escalate to a human, because the customer cannot be identified
- C. Pick the first account and correct course if the customer objects
- D. Ask the customer for another identifier, such as the email address or order number

**Answer:** D

**Why:** With several matches, ask for more identifiers instead of choosing by a heuristic. This is ambiguity the agent can resolve itself, so it is not yet an escalation.

**Decode:** Several matches: ask, do not guess, do not escalate.

### P42 | Domain 5 | Task 5.6 | Choose 2

A synthesis subagent merges findings from six subagents into a report. Reviewers find that the report's statements can no longer be traced to sources, and that a 2019 market-size figure and a 2024 figure were reported as a contradiction. Which requirements on the upstream subagents fix both problems? (Choose 2)

- A. Return each claim with a structured mapping to its source: URL or document name, plus the excerpt
- B. Report only the findings on which all sources agree, so the report contains no contradictions
- C. Return longer prose summaries, so that more of each source's context reaches the synthesis subagent
- D. Include the publication or data-collection date with each finding passed to synthesis

**Answer:** A, D

**Why:** Claim-source mappings carry attribution through synthesis, and dates stop differences over time being read as contradictions. Longer prose is the opposite of structured, and dropping disagreements hides contested findings.

**Decode:** Lost attribution: claim-source mapping. False contradiction: dates.

### P43 | Domain 5 | Task 5.5

A claims-extraction system routes documents to human review by pulling every twentieth document from the queue. Reviewers say most of what they see is clean, while errors in handwritten addenda reach customers. The team has field-level confidence scores but does not use them. Which redesign BEST uses limited reviewer time?

- A. Send low-confidence or self-contradictory extractions to reviewers first, and audit a stratified sample of the rest
- B. Double the sampling rate to every tenth document, so reviewers see twice as many extractions as now
- C. Stop human review and have a second model check every extraction, escalating only when the two disagree
- D. Send every document that contains handwriting to review, and let all the other documents go straight through

**Answer:** A

**Why:** Routing by calibrated field-level confidence and contradictions sends reviewers where errors are likely, and a stratified sample of high-confidence items still catches new error patterns. A fixed interval is random sampling.

**Decode:** 'Every twentieth document' is random sampling by another name.

## Timed set A (30 items, Exam mode at 2 minutes per item; keep unseen until its day)

### A01 | Domain 1 | Task 1.2, 1.3

A coordinator must gather pricing from five supplier portals. Each lookup is handled by a subagent and takes about 40 seconds, and no lookup needs another's result. The coordinator currently issues one Task call, waits, then issues the next, so a run takes over three minutes. Which change gives the largest latency reduction without altering the subagents?

- A. Give each subagent a shorter system prompt so that each 40-second lookup completes sooner
- B. Move the five lookups into one subagent that visits the portals in sequence, saving four spawns
- C. Emit the five Task calls in a single coordinator response so the subagents run in parallel
- D. Have each subagent pass its result directly to the next one, so the coordinator is not a bottleneck

**Answer:** C

**Why:** Parallel subagents are spawned by emitting multiple Task calls in one coordinator response. The other options keep the work sequential or break hub-and-spoke routing.

**Decode:** 'No lookup needs another's result' and 'one, wait, next': parallel Task calls in one response.

**Today:** the Agent SDK tool is named Agent (it shows as Task in the init tool list). The exam uses the guide name, Task.

### A02 | Domain 1 | Task 1.2, 1.3

A report-writing subagent receives from the coordinator a single block of text in which findings, source URLs and page numbers are run together in sentences. The finished report attributes several statistics to the wrong documents. Which change to how context is passed BEST prevents this?

- A. Pass only the findings, and have the report writer look up the sources again when it needs them
- B. Shorten the findings so that there is less text in which statistics and sources can be mixed up
- C. Ask the report writer to double-check every citation against the text before it finishes the report
- D. Pass the findings as structured data that keeps each piece of content separate from its source metadata

**Answer:** D

**Why:** Separating content from metadata (URLs, document names, page numbers) in what is passed to a subagent preserves attribution. Asking for a double-check cannot recover a pairing that the input never made clear.

**Decode:** Misattribution starts in the handoff format, not in the writer.

### A03 | Domain 1 | Task 1.2, 1.3

After a first synthesis, a coordinator finds that its report on electric-vehicle charging covers hardware and pricing but says nothing about grid capacity, which the user asked about. Which behavior matches the iterative refinement loop the guide describes?

- A. Find the gap in the synthesis, send a targeted grid-capacity query to the right subagent, and synthesize again
- B. Ask the synthesis subagent to add a section on grid capacity from its general knowledge of the topic
- C. Return the report as it is, with a note that grid capacity was out of scope for this research run
- D. Rerun the entire pipeline from the beginning with the same subtasks, in case the first run missed it

**Answer:** A

**Why:** The coordinator evaluates the synthesis for coverage, re-delegates targeted queries for what is missing, and re-runs synthesis until coverage is sufficient.

**Decode:** Gap found after synthesis: targeted re-delegation, not a full rerun and not invention.

### A04 | Domain 1 | Task 1.4, 1.5

A customer writes: 'My order arrived damaged, I was also charged twice, and I need to change my delivery address for next month.' The support agent handles the damage claim, closes the conversation, and the other two concerns are lost. Which design BEST handles such requests?

- A. Escalate every message that contains more than one concern, since multi-part requests are risky
- B. Split it into its concerns, investigate each with shared customer context, and merge the results into one reply
- C. Handle the first concern fully, then ask the customer to open a new conversation for each of the other two
- D. Raise the model's max_tokens so that it has enough room to address all three concerns in one long reply

**Answer:** B

**Why:** Multi-concern requests are decomposed into items, each investigated (in parallel where possible) with shared context, then synthesized into a single resolution.

**Decode:** Three concerns in one message is the guide's multi-concern pattern: split, investigate, combine.

### A05 | Domain 1 | Task 1.4, 1.5

When a support agent escalates mid-conversation, the human agent who picks up the case has to ask the customer to explain everything again, because the handoff note reads 'Customer needs help with refund.' Human agents do not see the AI transcript. What should the handoff contain?

- A. A link to the full transcript, which the human agent can request access to if they need the details
- B. The customer ID, the root cause found so far, the refund amount and the recommended next action
- C. An apology for the handoff and the customer's most recent message, so the human can pick up from there
- D. The model's confidence score for the conversation and its overall assessment of the customer's mood

**Answer:** B

**Why:** A structured handoff gives a human without the transcript what they need to act: customer details, root cause, amounts and the recommended action.

**Decode:** 'Do not see the transcript' is why the summary must be complete and structured.

### A06 | Domain 1 | Task 1.6

A compliance team reviews every vendor contract the same way: check the indemnity clause, check the data-protection clause, check termination terms, then produce a summary. The steps never vary and each contract is independent. An engineer proposes an agent that decides its own plan for each contract. What should the architect recommend?

- A. A single prompt that asks for all four outputs at once to save calls
- B. The adaptive agent, since dynamic planning is always more capable
- C. A coordinator with a subagent per contract that chooses which checks to run
- D. A fixed sequence of prompts, one per check, followed by a summary step

**Answer:** D

**Why:** A predictable, multi-aspect review whose steps are known in advance fits prompt chaining. Adaptive decomposition is for open-ended work where findings change the plan.

**Decode:** 'The steps never vary' is the mirror image of the legacy-codebase case: known path, chain.

### A07 | Domain 1 | Task 1.1

An engineer proposes replacing an agent's model-driven tool selection with a hard-coded decision tree, 'so behavior is predictable': if the message contains 'refund' call the refund tool, if it contains 'order' call the lookup tool. Which statement BEST reflects the guide?

- A. Predictability requires removing tool results from the conversation history, so the loop cannot drift
- B. Decision trees are the recommended way to make agents reliable, so the proposal should be adopted as written
- C. Model-driven selection should be used only when an agent has fewer than three tools; beyond that, use rules
- D. Model-driven tool choice adapts to the conversation and results; enforce must-hold rules with hooks or gates instead

**Answer:** D

**Why:** The guide contrasts model-driven tool choice with predefined decision trees. Reliability for particular rules comes from programmatic enforcement around the loop, not from replacing the loop with keyword routing.

**Decode:** The stem dresses keyword routing as 'predictable'. Keep the loop; enforce the few hard rules in code.

### A08 | Domain 1 | Task 1.7

A developer resumes a named Claude Code session after lunch. During the break they edited two of the files the session had analyzed. Everything else is unchanged. What is the BEST way to continue?

- A. Fork the session, discard the original, and continue the analysis in the forked copy
- B. Resume the session and tell the agent which two files changed so it re-reads just those
- C. Resume the session and say nothing about the edits, since the agent will notice the changes itself
- D. Start a new session and re-explore the whole codebase, since some of the analyzed files changed

**Answer:** B

**Why:** When the prior context is mostly valid, resuming is right, and the agent should be told about file changes so it can re-analyze only those files.

**Decode:** Two files changed, the rest valid: resume and inform. Compare with the case where a third of the files moved.

### A09 | Domain 2 | Task 2.3

A classification service calls Claude with one tool, record_classification, whose schema captures a category and a reason. The service has no use for a conversational reply, and every response must contain exactly that tool call. Which setting BEST fits?

- A. Force the tool: tool_choice with type tool and the name record_classification
- B. tool_choice set to auto, with a firm system prompt saying to always call record_classification
- C. tool_choice set to any, because any is always the strictest of the three settings
- D. No tool_choice at all; parse the category out of the model's text reply instead

**Answer:** A

**Why:** With one required tool, forced selection guarantees that exact call. any would also force a call when there is only one tool, but the forced form states the requirement precisely and is the strictest of the three.

**Decode:** 'Exactly that tool call' = forced. Know the order of strictness: auto, any, forced.

**Today:** Claude Opus 5.5, Sonnet 5.5 and Fable 5.x reject tool_choice any and forced tool with a 400 error (Opus 5 and Haiku 5.5 accept them). The exam follows the guide.

### A10 | Domain 2 | Task 2.3

A document-loading agent has a generic fetch_url tool. In testing it fetched login pages, image files and an internal admin page while looking for reports. The agent only ever needs to load published report documents. Which change BEST follows the guide?

- A. Keep fetch_url and add a second agent that reviews each fetch afterwards and discards the bad ones
- B. Keep fetch_url and list the forbidden URL patterns, such as login and admin pages, in the system prompt
- C. Replace fetch_url with a constrained load_document tool that checks the URL is a document of the expected kind
- D. Remove URL access entirely and ask users to paste the text of the documents they want analyzed

**Answer:** C

**Why:** The guide's example is replacing a generic fetch_url with load_document, which validates document URLs. A constrained tool removes the misuse instead of asking the model to avoid it.

**Decode:** Generic tool, misuse in testing: constrain the tool itself.

### A11 | Domain 2 | Task 2.4

A team's Claude Code setup connects to an MCP server whose code-search tool understands the company's build graph. Developers notice Claude Code almost always uses built-in Grep instead, and misses generated files that the MCP tool would find. The MCP tool's description reads 'Search.' What is the BEST fix?

- A. Disable the built-in Grep tool for all developers so that Claude Code has to use the MCP tool
- B. Improve the MCP tool's description so it explains what the tool finds and when it beats Grep
- C. Move the server from .mcp.json to each developer's ~/.claude.json so it loads with higher priority
- D. Add a rule to the project CLAUDE.md saying that Grep is deprecated in this repository

**Answer:** B

**Why:** Weak MCP tool descriptions make the agent default to built-in tools. Enhancing the description is the guide's fix.

**Decode:** One-word description plus a fallback to built-ins: description quality.

### A12 | Domain 2 | Task 2.2

A web-search subagent hits a rate limit on its second query. Under the current design it immediately reports failure to the coordinator, which restarts the research task. Rate limits clear within seconds. Which behavior is BEST?

- A. Have the coordinator disable the search subagent for the rest of the run after the first rate limit
- B. Report every error to the coordinator at once, so that the coordinator has full visibility into the run
- C. Retry locally, and report to the coordinator only if it still fails, with what was tried and any partial results
- D. Return an empty result so the workflow continues and the coordinator never has to restart the task

**Answer:** C

**Why:** Subagents recover locally from transient failures and propagate only what they cannot resolve, with attempts and partial results.

**Decode:** Transient and short-lived: local recovery first, then structured escalation upward.

### A13 | Domain 2 | Task 2.1

A support agent has well-written tool descriptions, yet it calls escalate_to_human whenever a customer message contains the word 'urgent', even for simple questions. The system prompt includes the line 'Urgent issues must be escalated.' What should the team examine?

- A. The system prompt wording, which creates a keyword association that overrides the tool descriptions
- B. The escalate_to_human tool's input schema, which may accept urgency as a required parameter
- C. The model's max_tokens setting, which may be cutting off its reasoning before it chooses a tool
- D. The number of tools the agent has, which may be too high for reliable selection between them

**Answer:** A

**Why:** System prompt wording can create unintended keyword-to-tool associations. The guide says to review prompts for keyword-sensitive instructions that override good descriptions.

**Decode:** 'Well-written descriptions' sends you elsewhere: the system prompt.

### A14 | Domain 3 | Task 3.6

A CI job has Claude Code generate a change and then, in the same invocation, review that change before opening a pull request. Reviewers downstream keep finding issues the built-in review passed. Which adjustment follows the guide?

- A. Add 'review as a skeptical senior engineer' to the generation prompt for that invocation
- B. Run the review as a separate Claude Code invocation that did not generate the change
- C. Ask the same invocation to review the change twice before it opens the pull request
- D. Skip the automated review and rely on human reviewers to catch issues in the pull request

**Answer:** B

**Why:** Session isolation: the session that generated code is weaker at reviewing it than an independent review instance.

**Decode:** 'In the same invocation' is the flaw. Independent instance.

### A15 | Domain 3 | Task 3.6

A script calls headless Claude Code and expects a JSON object with a findings array, each finding having file, line and severity. Roughly one run in fifteen returns extra commentary around the JSON or omits severity, and the script fails. The prompt already says 'Return only JSON.' Which change is MOST reliable?

- A. Add 'IMPORTANT: return only JSON, with no commentary before or after it' to the prompt
- B. Use --output-format json together with --json-schema describing the findings structure
- C. Strip any non-JSON text with a regular expression in the script before it parses the output
- D. Lower the number of findings requested per run so that each JSON object is shorter

**Answer:** B

**Why:** --output-format json with --json-schema enforces structured output in CI. Prompt wording and post-hoc cleanup do not guarantee the shape.

**Decode:** A prompt already asks for JSON and still fails: enforce with the schema flag.

### A16 | Domain 3 | Task 3.1, 3.3

A developer keeps a personal preference in Claude Code: explanations in short bullet points. They also contribute to four repositories, each with its own team conventions. Where should the personal preference live so that it applies everywhere without affecting teammates?

- A. In a .claude/rules/ file committed to each repository
- B. In each repository's root CLAUDE.md
- C. In the developer's user-level ~/.claude/CLAUDE.md
- D. In a project-scoped slash command

**Answer:** C

**Why:** User-level memory is personal, applies across the developer's projects and is not shared through version control.

**Decode:** Personal and everywhere: user level. The flip side of the 'new teammate is missing the rules' question.

### A17 | Domain 3 | Task 3.2

A team's /scaffold skill needs a service name and a port. Developers often invoke it with no arguments, and the skill guesses. Separately, the team's naming standards should apply to all work in the repository, not only when the skill runs. Which configuration is BEST?

- A. Add an argument-hint to the skill's frontmatter, and put the naming standards in the project CLAUDE.md
- B. Put the naming standards inside the skill, and tell developers to run it first thing each day
- C. Add context: fork to the skill so that it stops to ask for the service name and port
- D. Convert the skill into a section of the project CLAUDE.md so that it is always loaded

**Answer:** A

**Why:** argument-hint prompts for required parameters. Always-on standards belong in CLAUDE.md; skills are for on-demand workflows.

**Decode:** Missing arguments: argument-hint. Always-on standards: CLAUDE.md, not a skill.

### A18 | Domain 3 | Task 3.4, 3.5

A stack trace points to a null check missing on one line of one file, and the developer knows the fix. A colleague insists that all changes go through plan mode 'for safety.' What does the guide suggest?

- A. Use the Explore subagent first to map the whole codebase, then decide whether a plan is needed
- B. Plan mode is required for every change regardless of size, because it is the safer of the two modes
- C. Direct execution suits a small, well-scoped change like this; plan mode is for complex or architectural work
- D. Fork the session before making the change, so the original can be restored if the fix goes wrong

**Answer:** C

**Why:** Direct execution fits simple, clear, single-file fixes. Plan mode earns its cost on large, multi-file or architectural changes.

**Decode:** The reverse trap: the more controlled option (plan mode for everything) is wrong when the change is small and clear.

### A19 | Domain 3 | Task 3.4, 3.5

A developer starts a planning session for a large refactor. Mapping the module dependencies produces thousands of lines of search output, and by the time design begins, the session has little context left. Which approach BEST preserves the main context?

- A. Paste the full dependency map into the project CLAUDE.md so that it is always available during design
- B. Run /clear after discovery and continue the design from the developer's own notes
- C. Use the Explore subagent for the discovery, so that only its summary returns to the main session
- D. Run the discovery with direct execution instead of plan mode, since plan mode produces more output

**Answer:** C

**Why:** The Explore subagent isolates verbose discovery output and returns summaries, keeping the main context for design.

**Decode:** Verbose discovery crowding out design: Explore subagent.

### A20 | Domain 4 | Task 4.1, 4.2

An automated reviewer reports four categories: security, bugs, performance and documentation style. The first three are accurate. Documentation-style comments are wrong about 60% of the time, and developers have begun dismissing all automated comments. The team cannot fix the style prompt this week. What should they do now?

- A. Add 'be more careful with documentation-style comments' to the reviewer's prompt
- B. Hide all automated comments from developers until every category is accurate
- C. Temporarily disable the documentation-style category while its prompt is improved
- D. Lower the severity of every comment so that developers feel less interrupted by them

**Answer:** C

**Why:** A high false-positive category erodes trust in the accurate ones. The guide's step is to disable it temporarily while improving its prompt.

**Decode:** One noisy category poisoning three good ones: switch it off for now.

### A21 | Domain 4 | Task 4.1, 4.2

A team's extraction prompt handles research papers with inline citations well, but fails on papers that use a bibliography section, and on papers where the methodology is described inside the results instead of under its own heading. Instructions describing these variants have not helped. Which change is MOST likely to?

- A. Tell the model explicitly that papers vary in structure and that it should adapt to each one
- B. Add a few examples that cover the variants: one with a bibliography, one with embedded methodology
- C. Split the prompt into two prompts, chosen by a keyword check for the word 'Bibliography'
- D. Reject papers that do not follow the common layout and route them to a manual queue

**Answer:** B

**Why:** Few-shot examples covering document variants (inline citations versus bibliographies, methodology sections versus embedded details) help the model generalize where instructions did not.

**Decode:** Layout variants plus 'instructions have not helped': examples of each variant.

### A22 | Domain 4 | Task 4.3

An incident-report extractor classifies each report's cause using an enum: hardware, software, network, human_error. Analysts find about 9% of reports, such as a flooded server room, are forced into one of the four. They want accurate categories without redesigning the schema each time a new cause appears. Which schema pattern fits?

- A. Add more specific enum values for every cause seen so far
- B. Add an 'other' value to the enum with a companion detail string
- C. Add a required confidence number next to the enum
- D. Replace the enum with a free-text field

**Answer:** B

**Why:** An enum with 'other' plus a detail field keeps the categories extensible. Free text loses the structure; adding values each time is the redesign they want to avoid.

**Decode:** 'Forced into one of the four' and 'without redesigning each time': other plus detail.

### A23 | Domain 4 | Task 4.4

A team wants to learn which code constructs cause their automated reviewer to produce findings that developers dismiss. Today each finding has only a message and a line number. Which addition to the output BEST supports that analysis?

- A. A second review pass that re-checks every dismissed finding and reports whether it was valid
- B. A count of total findings per pull request, tracked over time to see whether the noise is falling
- C. A longer, more detailed message for each finding, so developers understand why it was raised
- D. A detected_pattern field on each finding, so dismissed findings can be grouped by the construct behind them

**Answer:** D

**Why:** Tracking a detected_pattern field lets the team analyze which constructs trigger dismissed findings and target the prompt accordingly.

**Decode:** Analysis by construct needs a structured field naming the construct.

### A24 | Domain 4 | Task 4.5

A team plans to send 50,000 documents through the Message Batches API using a new extraction prompt that has only been tried on three documents. What should they do before submitting the full batch?

- A. Refine the prompt on a sample of documents first, to raise the first-pass success rate
- B. Submit everything now and fix the failures afterwards, since batch processing is cheap
- C. Send the documents synchronously instead, so that any errors appear sooner
- D. Split the run into fifty batches of 1,000 documents and submit them all at the same time

**Answer:** A

**Why:** Refining the prompt on a sample before a large batch run raises first-pass success and avoids paying for and waiting on avoidable failures.

**Decode:** New prompt, huge run: sample first.

### A25 | Domain 4 | Task 4.5

An engineer wants to run an agentic workflow in a single Message Batches API request: the model calls a search tool, reads the result, then calls a second tool based on what it found. Which limitation applies?

- A. Batch results cannot be matched to their requests, so the second call could use the wrong result
- B. Batch requests cannot define tools at all, so the search tool would not be available to the model
- C. Batch requests cannot include a system prompt, so the workflow's instructions would be lost
- D. A batch request cannot carry out multi-turn tool calling, so the round trips cannot happen inside it

**Answer:** D

**Why:** The Batches API does not support multi-turn tool calling within one request. Each request is a single call; a loop that needs tool results belongs on the synchronous API.

**Decode:** Tool round trips need a live loop. Batch is one shot per request.

**Today:** this holds for your own tools. Server tools such as web search run their loop inside one batch request.

### A26 | Domain 5 | Task 5.1

A long case summary is given to a model for a decision. The key restriction, that the customer's contract forbids substitutions, sits in the ninth of eighteen paragraphs, and the model's recommendation ignores it. Which restructuring addresses the likely cause?

- A. Move the restriction into a separate conversation that the model reads before making the decision
- B. Repeat the whole summary twice in the prompt so that every paragraph appears in a prominent position
- C. Put key findings first and use explicit section headers, since the middle of a long input is most likely missed
- D. Shorten every paragraph by the same amount so that the whole summary fits in less context

**Answer:** C

**Why:** Models handle the start and end of long inputs well and may miss the middle. Key findings first, with section headers, offsets the position effect.

**Decode:** 'Ninth of eighteen paragraphs' is lost in the middle.

### A27 | Domain 5 | Task 5.1

In a research pipeline, the synthesis agent has a small context budget. Upstream agents currently send it their full reasoning, several pages each. Synthesis quality is dropping as inputs are truncated. What should the upstream agents send instead?

- A. Structured data: the key facts, citations and relevance scores
- B. Their full reasoning, split across several shorter messages
- C. Nothing; the synthesis agent should query the sources itself
- D. Only their final conclusions, one line from each agent

**Answer:** A

**Why:** When downstream budgets are tight, upstream agents return structured data (facts, citations, relevance scores) instead of verbose reasoning. One-line conclusions drop the citations synthesis needs.

**Decode:** Tight downstream budget: structured facts with citations, not prose and not bare conclusions.

### A28 | Domain 5 | Task 5.2

A support system escalates when the model's self-reported confidence is below 0.7 or when a sentiment score shows the customer is upset. Result: calm customers with complex policy exceptions are handled badly by the agent, while annoyed customers with simple questions wait for humans. Which redesign is BEST?

- A. Lower the confidence threshold to 0.5 and raise the sentiment threshold so fewer calm customers wait
- B. Define explicit escalation criteria, such as policy gaps and requests for a human, with a few examples
- C. Escalate every conversation that runs longer than ten turns, since long cases are usually complex
- D. Add a second model that rates the first model's confidence, and escalate when the two disagree

**Answer:** B

**Why:** Sentiment and self-reported confidence are unreliable proxies for complexity. Explicit criteria with few-shot examples define when to escalate.

**Decode:** Both current triggers are the proxies the guide rejects. Replace, do not tune.

### A29 | Domain 5 | Task 5.3

A coordinator receives from its search subagent the status 'search unavailable' and nothing else. It cannot tell whether to retry, try a different source, or continue without web results. What should the subagent's error response have included?

- A. A success status with an empty result set, so that the workflow is not blocked
- B. A request that the coordinator terminate the run and report the outage to the user
- C. The failure type, the query it attempted, any partial results, and possible alternatives
- D. An apology, an estimate of when search will be back, and a suggestion to try again later

**Answer:** C

**Why:** Generic statuses hide the context a coordinator needs. Structured error context (failure type, attempted query, partial results, alternatives) lets it choose a recovery.

**Decode:** Same shape as the guide's sample question 8.

### A30 | Domain 5 | Task 5.6

A research report mixes quarterly revenue figures, a narrative of recent regulatory news and a list of technical risks. All three are currently rendered as long paragraphs, and readers struggle to compare the figures. What does the guide suggest for the report's structure?

- A. Match the form to the content: tables for the figures, prose for the news, lists for the risks
- B. Render everything as bullet lists so that nothing is missed and the report is easy to scan
- C. Render everything as tables for consistency, with a column for the source of each item
- D. Remove the figures from the report and link to the original sources for readers who need them

**Answer:** A

**Why:** The guide's provenance guidance includes rendering content by type: financial data as tables, news as prose, technical findings as lists.

**Decode:** Three content types, three formats.
