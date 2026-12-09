# Claude Certified Developer - Professional (CCDV-P)

Guide v1.0, effective November 2026 (unchanged by the Dec 7, 2026 updates). 70 items (60 scored, 10 unscored and not identified), 120 minutes, about 1 minute 43 seconds per item, scenario-based multiple choice and multiple response where each item says how many to select. Pass 720. Fee $175.

**Target candidate:** senior and staff software engineers, platform and SRE engineers extending into LLM systems, and solutions engineers who own production Claude systems. Expected: daily work with the Claude APIs and SDKs (Messages API, Agent SDK, Claude Managed Agents), Claude Code and MCP; observability, CI/CD evaluation gates and multi-tenant environments; at least one tool-using agent built and deployed in production. No prerequisite; the Developer Foundations certification is recommended and **its scope is assumed knowledge**.

## Domains and skills

**Domain 1: Advanced Agent Architecture and Orchestration (17%)**: Multi-Agent Orchestration; Durable Execution and State Management; Architecture Selection at Scale; Context and Memory Architecture.

**Domain 2: Production Integration, Reliability, and Knowledge Grounding (20%)**: Reliability Engineering for Claude Services; Scale and Throughput Management; Production MCP and Change Management; Retrieval and Knowledge Grounding at Scale.

**Domain 3: Observability and Production Monitoring (12%)**: Telemetry and Instrumentation; Production Monitoring and Alerting; Trace Analysis at Scale.

**Domain 4: Advanced Debugging and Incident Response (10%)**: Complex Failure Diagnosis; Incident Response and Learning Loops.

**Domain 5: Evaluation Engineering and Quality Assurance (12%)**: Evaluation System Design; LLM-as-Judge Engineering; Online Quality Measurement.

**Domain 6: Cost and Latency Optimization at Scale (8%)**: Cost Architecture at Scale; Latency Engineering.

**Domain 7: Runtime Guardrails and Production Security (11%)**: Runtime Guardrail Systems; Threat Defense and Adversarial Testing for Agentic Systems; Identity, Secrets, and Audit at Scale.

**Domain 8: Agent Fleet Operations for Software Delivery (10%)**: Parallel Agent Orchestration for Engineering Work; Verification and AI Code Review Operations; Unattended and Event-Driven Agent Operations; Organization-Wide Coding Agent Configuration.

## What the guide's sample questions teach

- **Branch on the stop condition.** A fallback path that treats rate limits, output-length stops and refusals alike fails all three: back off on rate limits, raise the output budget on length stops, route refusals to safety handling.
- **Calibrate the judge before trusting it.** An LLM-as-judge with weak human agreement and strong position bias needs order-bias control and recalibration against human labels, and should lose gating authority until then.
- **Injection is stopped outside the model.** When a prompt-injected ticket makes an agent email another customer's record, the fix is deterministic: recipient allowlisting or approval on the email tool, and CRM access scoped to the ticket's account.

## How to coach it

- Check Developer Foundations knowledge first (the CCDV-F file), since it is assumed.
- Practice from artifacts: traces, telemetry, cost reports, eval results, incident timelines. Write items that hand the learner one and ask for the diagnosis or the next control.
- Favor deterministic controls, measured evaluation and operational discipline; the samples reward fixes outside the model over prompt wording.

## The guide's recommended preparation

- Self-assess against the blueprint; review the Developer Foundations guide.
- Read the official documentation for the Claude API, the Agent SDK, Claude Managed Agents, Claude Code (hooks, Skills, plugins, headless operation) and MCP, including first-party versus cloud-platform differences.
- Operate at least one tool-using Claude agent in production with distributed tracing, cost telemetry, SLIs and SLOs, a release-gating evaluation suite, layered guardrails, and incident response with postmortems.
- Practice diagnosing multi-agent and nondeterministic failures from traces, calibrating an LLM judge against human labels, designing fallbacks and backpressure, choosing context and memory policies, modeling fleet cost and latency, red-teaming a tool-using agent, and running parallel and unattended coding agents.
- Work the guide's sample questions. No single course is required.
