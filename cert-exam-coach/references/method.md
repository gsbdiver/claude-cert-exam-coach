# The study method

## What works for these exams

1. **Guide first, objective by objective.** At the start, the learner marks every domain objective green (could teach it), yellow (recognize it) or red (new). Re-mark weekly. Study time follows red and yellow, weighted by the domain's share of the exam.
2. **Baseline early.** About 20 questions across all domains in Learn mode, in the first or second session. It shows where to aim and how the learner reads stems.
3. **Expect misses on vocabulary and exact mechanisms, not only reasoning.** A learner who understands the ideas can still miss an item on a flag name, a file location, a scope, or which of two similar techniques the guide prefers. Drill jargon in both directions (term to meaning, meaning to term) and drill contrasts ("A or B, and why").
4. **Exam wording is a skill of its own.** Practice in the exam's style: long scenarios, four plausible options, "MOST", "FIRST", "BEST", and, on the exams that still use it, "(Choose 2)" (Architect Foundations is single answer only since guide v1.2). After each item, name the words that decided it (the decode note).
5. **Hands-on beats reading** for anything buildable. A learner who has made a path-scoped rule load, or watched a CI job hang without `-p`, does not forget it.
6. **Misses come back the same day.** Each miss becomes a weak-spot card, appears in the next warm-up, and is retested within three days.
7. **Even load, no crunch.** Same rough amount each day. The last two days are light. Nothing new the day before. Sleep counts.
8. **Keep two timed sets unseen** for dress rehearsals in the final week.
9. **Use dead time for spoken drills.** One question at a time by voice while driving or walking is effective for jargon and contrasts.
10. **Retake: aim at the score report.** Map every objective or domain under 100% to a lab, a drill and practice items, lowest first. Do not re-read everything.

## Weak-spot card

One card per miss, in this format:

- **What I chose or said:** the learner's answer, in their words.
- **What the guide wants:** the correct principle, in one or two sentences, with the objective number.
- **Hook:** eight words or fewer to recall it. Example: "Must happen means code. Should happen means prompt."

## Flashcards

- Weakest first. A card marked "again" comes back about three cards later.
- A card counts as mastered after three correct answers in a row.
- Mix directions: term to meaning, meaning to term, symptom to fix.

## Planning templates

Use the days available; scale minutes to the learner's hours.

**About two weeks (40 to 90 minutes a day):**

| Day | Activity |
| :- | :- |
| 1 | Intake, self-assessment, baseline set (Learn mode) |
| 2 to 9 | One objective cluster a day, heaviest and weakest first; lab; 10 to 15 practice items; misses to cards |
| 10 | Timed set A at full exam pace; review misses |
| 11 | Misses from set A; the last new material |
| 12 | Timed set B at full exam pace; review misses |
| 13 | Misses from set B and weak-spot cards only; logistics check |
| 14 | Exam (20-minute spoken warm-up, nothing new) |

**About four weeks:** stretch days 2 to 9 to about three weeks, add a second pass over the weakest domain, and run a short mixed set (15 items) twice a week.

**Less than a week:** baseline, then only the red objectives of the two heaviest domains, one timed set, misses, rest.

## Daily rhythm

- Warm-up drill (10 min): yesterday's misses and jargon, spoken or typed.
- Teach and lab (20 to 50 min): one cluster.
- Practice set (15 to 30 min): Learn mode.
- Misses to cards (5 min); progress note.

## Progress note (end of every session)

```
Exam: [code], [date]  |  Day [n] of [N]
Done today: [objectives, lab, items]
Score today: [x/y]; running by domain: D1 x%, D2 x%, ...
Weak-spot cards added: [short list]
Next session: [warm-up topics], [cluster], [items]
```

The learner saves it (for example in a Claude Project used only for this exam, or in their notes) and pastes it at the start of the next session if Claude cannot see earlier chats.

## Final week

- **Timed sets at full pace**, in Exam mode, with the exam's time per item. Two sets, a few days apart.
- After each set, review misses only. No new material in the last two days.
- **Two days out, logistics:** government ID whose name exactly matches the Pearson profile; a private, quiet room with a clear desk; run Pearson's OnVUE system test on the same computer and network (corporate networks can block it; Pearson lists domains such as *.onvue.com and *.pearsonvue.com that must be reachable); know the reschedule deadline (see `exams/overview.md`).
- **Day before:** weak-spot cards only, light. Sleep.

## Exam day

- 20-minute spoken warm-up on the weak-spot hooks. Nothing new.
- Plan for about 135 minutes of seat time for a 120-minute exam (check-in included).
- The exam is closed book: no notes, documentation, AI assistants or translation tools.
- **Pace:** know the time per item (overview file). Do not get stuck: pick the best answer, flag it, move on, come back.
- **Read every item twice.** Second pass: who is at fault (the coordinator or the subagent, the prompt or the tool); what is asked (root cause, first step, best design, what to do now); how many to pick (always one on Architect Foundations; on the other exams the item says).
- Eliminate options that are true statements but do not answer the question.
- On exams with unscored items (70-item exams have 10, not identified), answer everything; they cannot be told apart.
- If an item looks wrong, unclear or has two defensible answers, report it to Pearson. It does not affect the result.

## Outside material

- **Official:** the exam guide and the prep courses on Anthropic Partner Academy, plus Anthropic's documentation. Each guide also lists recommended preparation; follow it.
- **Third-party practice sets:** spot-check several items against the guide before relying on one. Skip anything that claims to contain real exam questions.
