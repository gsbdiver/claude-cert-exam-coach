# Claude Certified Architect - Professional (CCAR-P)

Guide effective for exams on or after **Dec 7, 2026** (document version 1.1, "Updated Dec 7"). Exams through Dec 6 used an earlier guide with different domain weights and objectives; make sure the learner studies the right one. 70 items (60 scored, 10 unscored and not identified), 120 minutes, about 1 minute 43 seconds per item, scenario-based multiple choice where each item says how many to select. Pass 720. Fee $175.

**Target candidate:** mid- to senior-level technical professionals who design, build and deliver production Claude solutions (solution architects, AI/ML engineers, technical leads, senior engineers), with three or more years of systems architecture or platform engineering and at least six months of hands-on production work with Claude. No prerequisite; the Foundations certification (CCAR-F) is recommended and **its scope is assumed knowledge**.

The skill names below are the guide's. The guide gives each skill a sentence describing the situation and the judgment expected; read those in the PDF before teaching a skill.

## Domains and skills

**Domain 1: Solution Design and Architecture (18%)**
1. Task Delegation Between Claude and Humans
2. End-to-End Architecture Evaluation
3. Architectural Pattern Selection
4. Orchestrator and Subagent Decomposition
5. Value-Based Architectural Decisions
6. Deployment Surface and Agent Runtime Selection

**Domain 2: Claude Models, Prompting, and Context Engineering (13%)**
1. Model Tier Selection
2. System Prompt Diagnosis and Revision
3. Prompting Technique Selection
4. Context Composition and Token Economics
5. Cache Breakpoints and Reusable Packaging
6. Reasoning Effort and Context Lifecycle

**Domain 3: Integration (21%)**
1. Least-Privilege Tool Configuration
2. Authentication and Authorization Posture
3. Relieving the Binding Performance Constraint
4. Instrumentation and Monitoring Gaps
5. Retrieval Architecture Selection
6. Connection Mechanism Selection
7. Progressive Discovery vs. Monolithic Context Loading
8. Production Reliability Controls

**Domain 4: Evaluation, Testing, and Optimization (17%)**
1. Evaluation Coverage Gaps
2. Deriving Evaluations from Business Processes
3. LLM-as-Judge Design and Bias
4. Experimental Design for Configuration Comparison
5. Root-Cause Isolation from Logs and Traces
6. Cost and Latency Optimization
7. Model Version Migration

**Domain 5: Governance, Safety, and Risk Management (16%)**
1. Guardrail Placement
2. Prompt Injection Surface and Controls
3. Risk Assessment and Ranking
4. Human-in-the-Loop Checkpoints
5. Architectural Controls for Compliance Obligations
6. Bias Source Identification and Mitigation

**Domain 6: Stakeholder Communication and Lifecycle Management (7%)**
1. Unsupportable Commitments in Requirements and SLAs
2. Architecture Decision Records
3. Operational Handoff Completeness

**Domain 7: Developer Productivity and Operational Enablement (8%)**
1. Packaging and Distributing Claude Code Workflows
2. Agent SDK and Claude Code Configuration
3. Accountability for AI-Generated Code

## What the guide's sample questions teach

- **Find the binding constraint.** A firm whose inputs must stay inside its cloud provider's boundary deploys through that cloud's marketplace surface and accepts feature lag and owning the agent runtime and session state. Zero data retention governs retention, not residency.
- **Retries replay side effects.** A payment tool retried after client timeouts creates duplicates; attach an idempotency key so repeats return the original result. Tuning timeouts only lowers the frequency; prompts and model behavior are not guards.
- **Gate by reversibility and stakes.** Keep a pre-execution human gate only on the irreversible, costly step (an immediate charge); let reversible steps run with audit logs and constraints. Post-execution review cannot undo a charge, and self-reported confidence is not a control.

## How to coach it

- Start by checking Foundations-level knowledge (use the CCAR-F files); gaps there cost points here.
- Items are judgment calls between real trade-offs. Write practice items that hand the learner an artifact to reason from: a short architecture description, a config file, a log or trace excerpt, evaluation results, or a draft SLA, as the guide's preparation advice suggests.
- Weight study time by the new weights: Integration (21%), Solution Design (18%), Evaluation (17%) and Governance (16%) carry most of the exam; Stakeholder Communication dropped to 7%.
- This version has a skill on choosing the deployment surface and agent runtime, and its preparation advice covers feature and data-handling differences across the Anthropic API, Amazon Bedrock, Google Vertex AI and Microsoft Foundry, plus the Agent SDK and Claude Managed Agents. Check current docs before teaching specifics.

## The guide's recommended preparation

- Study the blueprint and self-assess against each objective; review the CCAR-F guide.
- Read Anthropic's documentation and engineering guidance for the Claude Developer Platform, Agent Skills, Claude Code, the Claude Agent SDK, Claude Managed Agents and MCP, including feature availability and data handling across the Anthropic API, Amazon Bedrock, Google Vertex AI and Microsoft Foundry.
- Design and deliver at least one end-to-end production Claude solution: model and surface selection, prompt and context engineering, retrieval or tool integration, an evaluation suite, observability and layered guardrails.
- Practice reviewing architecture diagrams, configuration files, logs, traces, evaluation results and code.
- Work the guide's sample questions. No single course is required, and no resource guarantees a pass.
