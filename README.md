# Claude certification exam coach

A Claude skill that coaches you through any of Anthropic's five Claude certification exams: Associate Foundations (CCAO-F), Developer Foundations (CCDV-F), Developer Professional (CCDV-P), Architect Foundations (CCAR-F) and Architect Professional (CCAR-P).

It asks a few intake questions, runs a baseline set, builds a dated study plan, drills you (typed or by voice), gives exam-style practice in Learn mode or timed Exam mode, turns misses into weak-spot cards, and walks you through hands-on labs. Architect Foundations has the most depth: 109 original practice questions, 9 labs, a glossary and contrast cards, all updated for exam guide v1.2 (December 2026), which made that exam single answer only and added Claude Code enforcement, CI controls and context topics. The other exams are covered from their current official guides, including the three that changed on Dec 7, 2026.

## Install

**Claude (web or desktop app):** download `cert-exam-coach.zip` from the [latest release](https://github.com/gsbdiver/claude-cert-exam-coach/releases/latest). In Claude, click Plugins in the sidebar, then Add > Upload plugin, and choose the zip. If your sidebar shows Customize instead: Customize > Skills > + > Create skill > Upload a skill. Make sure the skill is turned on. Skills need code execution turned on; on Team and Enterprise plans an owner controls that setting.

**Claude Code:** copy the `cert-exam-coach` folder into `~/.claude/skills/`.

## Start

Use Opus 5.5 (or the strongest model your plan offers) at High effort: click the model name next to the send button, then Effort. Switch to Max when you ask for a full timed practice set. Then paste:

> Use the cert-exam-coach skill. I'm preparing for [exam code] on [date]. I can study about [X] hours a week. Start with your intake questions and a baseline set.

## Ground rules

- The official exam guide decides what is in scope. Exam facts were checked on Dec 17, 2026; always confirm against the current guide.
- It never uses, asks for or repeats real exam questions. The practice items are original, written from Anthropic's public exam guides. Candidates agree not to share exam content, so please keep it that way.
- Where an exam guide and today's product differ, it teaches the guide's answer for the exam and warns you about current behavior in the labs.

## About

Made by Jason Holloway, CFO at Burkland Associates and [Claude Certified Architect - Professional](https://www.credly.com/badges/f3802401-68a9-4f5a-850b-b4cbb4ba4102/public_url). For help bringing Claude into your company's finance and operations work, reach him on [LinkedIn](https://www.linkedin.com/in/jason-s-holloway/). Corrections and ideas are welcome there too.

Free to use and share. If you pass it on, please keep the credit.

Independent study aid, not made or endorsed by Anthropic. Version 1.1, December 2026.
