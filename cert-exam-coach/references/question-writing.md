# Writing and reading exam-style items

## Anatomy of a good item

1. **Anchor:** one objective (task statement or skill) from the current guide. Note its number.
2. **Scenario:** 2 to 5 sentences about a believable system, with concrete details (tool names, volumes, percentages, who complained). For the Architect Foundations exam, set it inside one of the guide's six scenarios.
3. **Symptom or requirement:** what is going wrong or what must hold.
4. **The ask:** MOST likely cause, BEST fix, FIRST step, MOST maintainable, LEAST loss of flexibility. "(Choose 2)" only for the exams whose guide still says each item states how many to select; never for Architect Foundations (single answer only since guide v1.2).
5. **Options:** four (sometimes five for "Choose 2"), similar length and tone, each a real technique a competent person might propose. Across a set, the correct option must not be the longest more often than chance: check the spread before using the set.
6. **Key:** exactly one correct option (or exactly N for "Choose N"), correct by the guide.

## Distractor patterns

Use these so wrong options are tempting:

- The right technique for a different problem (batch processing for a blocking check).
- A prompt instruction where the rule must always hold ("add IMPORTANT to the prompt").
- A vague quality instruction ("be conservative", "only report high-confidence findings").
- An oversized fix: a new classifier, a routing layer, a bigger model, a rebuild, when a description, an example or a setting fixes the root cause.
- More of the same: more retries, a higher iteration cap, a longer prompt, a larger context window.
- A true statement that does not answer the question asked.
- Self-review or self-reported confidence presented as a control.

Avoid: "all of the above", absolute giveaways ("never", "always") only in wrong options, an obviously silly option, and a correct option that is visibly longer than the rest.

## Difficulty dials

Turn these up as the learner improves, and aim at or above the difficulty of the guide's own sample questions.

- Fewer signposts: describe the symptom, not the concept ("answers drift into generic statements three hours in", not "context degradation").
- Exact mechanism recall: the precise flag, file, field or scope.
- Two-step reasoning: identify the cause, then pick the proportionate fix.
- Two options that are both reasonable, where the stem's one detail ("every developer who clones", "must finish before merge") decides.
- A tempting option that is half right: it fixes one of the two problems in the stem, and another option fixes both. (On exams with multiple-response items, the same trap appears as a second pick.)

## Explanation format (Learn mode and review)

```
Correct: B  (objective 2.3)
Why: one or two sentences in the guide's terms.
A: why it fails, one line.  C: ...  D: ...
Decode: the words in the stem that decided it.
```

## Item review checklist

Run this on every new item before it is used, and on any batch with Max effort:

- [ ] The key is right by the current guide, and no other option is defensible.
- [ ] "(Choose N)" appears exactly when there are N correct options, and never on an Architect Foundations item.
- [ ] In the batch, the correct option is the longest no more often than chance.
- [ ] No product detail that has changed since the guide (see `exams/ccar-f-exam-vs-current.md` for the Foundations exam); if the item tests the guide's framing, say so in the explanation.
- [ ] Options are parallel in length and form; no giveaway wording.
- [ ] Nothing in it came from a live exam.

## Stem words that decide the answer

| Words in the stem | Usually points to |
| :- | :- |
| "blocking", "pre-merge", "while the user waits" | synchronous calls, never batch |
| "overnight", "weekly", "nightly", "can wait" | the Message Batches API |
| "guarantee", "every time", "must never" | code: a hook, a gate, a schema, a forced tool |
| "inconsistent", "sometimes formats it differently" | a few targeted examples |
| "scattered across the codebase", "only when editing X files" | path-scoped rules |
| "every developer who clones", "the whole team" | project scope, committed to the repository |
| "only me", "experimental", "personal" | user scope |
| "first step", "MOST proportionate" | the smallest fix that removes the root cause |
| "explicitly asks for a person" | escalate now, without investigating first |

## How to choose among four fixes

1. Find the root cause the stem describes, then pick the option that removes it.
2. Prefer the proportionate first step to the bigger rebuild.
3. Must-always rules go in code (hook, gate, schema). Judgment calls go in the prompt (criteria, examples).
4. Wrong answers are usually real techniques used on the wrong problem.
5. A common lean is to reach for the most controlled option. It is right when the stem says a rule must hold every time or money and identity are involved. It is wrong when the stem asks for the first or most proportionate step, or when "control" means a separate classifier, a routing layer or a bigger model.
