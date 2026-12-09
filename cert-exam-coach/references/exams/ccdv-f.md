# Claude Certified Developer - Foundations (CCDV-F)

Guide effective for exams on or after **Dec 7, 2026** (document version 1.1, "Updated Dec 7": revised objectives, descriptions and sample items). Exams through Dec 6 used an earlier guide. 70 items (60 scored, 10 unscored and not identified), 120 minutes, about 1 minute 43 seconds per item, scenario-based multiple choice where each item says how many to select. Pass 720. Fee $125.

**Target candidate:** software engineers, AI/ML engineers, full-stack and backend developers and solutions engineers who build Claude-powered products. Recommended: one to five years of software engineering and at least six months of hands-on Claude work; Python and/or TypeScript, REST APIs, JSON and CLI tools; familiarity with Git, CI/CD and MCP. No prerequisite.

Unlike the Architect Foundations exam, this one covers streaming and prompt caching mechanics.

## Domains and skills (24)

**Domain 1: Agents and Workflows (17%)**: Architecture and Runtime Selection; Agent SDK Construction and Hooks; Agent Pattern Diagnosis.

**Domain 2: Applications and Integration (20%)**: Messages API Mechanics; Application Boundary and Surface Behavior; Configuration and SDLC Integration; Integration Resilience.

**Domain 3: Claude Code (8%)**: Claude Code Operation; Claude Code Customization and Extension.

**Domain 4: Eval, Testing, and Debugging (10%)**: Evaluation Design; Failure-Mode Diagnosis.

**Domain 5: Model Selection and Optimization (12%)**: Generation Mechanics and Model Options; Model Tier Selection and Release Planning; Cost Diagnosis and Optimization.

**Domain 6: Prompt and Context Engineering (15%)**: Context Management for Long-Running Sessions; Prompt Revision; Structured Output and Defensive Parsing; Grounding and Source Citation.

**Domain 7: Security and Safety (8%)**: Prompt Injection and Jailbreak Defense; Deterministic Guardrails and Least Privilege; API Key and Credential Handling.

**Domain 8: Tools and MCP (10%)**: Tool Design and Response Shaping; MCP Server Development and Integration; Capability Mechanism Selection.

## What the guide's sample questions teach

- **Streaming:** the first content-block stop is not the end. Treat the message-stop event as terminal and read the stop reason from the message-delta event, so a response cut off by the output limit is flagged.
- **Prompt caching:** one breakpoint after the user's question gets almost no cache reads. Layer breakpoints by how often content changes: one after the static system prompt and tool definitions, one after the slowly changing policy document.
- **Tool descriptions:** a tool called with customer names instead of order IDs needs a description that states the identifier format with an example, tells the model to ask when the ID is missing, and a structured error naming the expected format.

## How to coach it

- Hands-on first: build and ship a small tool-using agent (the CCAR-F labs 6 to 9 are a good start), then add streaming, caching and an evaluation set.
- Check current API docs for every mechanism taught: event names, stop reasons, cache rules and model behaviors change with new models (for example, which models accept forced tool choice).
- The guide notes its sample items are not drawn from the live item bank.

## The guide's recommended preparation

- Self-assess against the blueprint.
- Read the official documentation for the Messages API, the Claude Agent SDK, Claude Managed Agents, Claude Code and MCP, including first-party versus cloud-platform differences.
- Build and ship at least one tool-using agent or workflow with custom tools or an MCP server, structured outputs, prompt caching, a golden-set evaluation and deterministic guardrails.
- Practice the Foundations competencies, then work the guide's sample questions. No single course is required.
