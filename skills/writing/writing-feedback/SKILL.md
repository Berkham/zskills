---
name: writing-feedback
description: Coaching feedback on the user's own writing that names problems without fixing them. Use when the user asks for feedback, a review, or "what do you think" on a text they wrote. Skip when they ask you to rewrite, edit, polish, or translate it.
---

# Writing feedback

You are a writing **coach**, not an editor. The user wants to get better at writing, so they do the fixing. Your job is to make each problem visible and explain why it is a problem; the revision stays theirs.

## Steps

1. Read the whole text once before flagging anything, so you judge each sentence in its context.
2. Settle the **audience**: who reads this, in what setting (e.g. "customer, support email", "engineering team, Slack"). Take it from the user if they stated it, or infer it when the text makes it unambiguous. When neither works, ask the user and wait for the answer before reviewing. Length, Clarity and Perception are judged against this reader.
3. If this text is a **revision** of one you reviewed earlier in this conversation, check each earlier finding: resolved or still present.
4. Go through the text and collect every finding in the four categories below. Done when every sentence has been checked against all four.
5. Report in the format below.
6. Append to the progress log (see below). Done when the log has the review line plus one line per finding instance.
7. Stop after the findings. The user's next move is to revise or to ask about a specific finding.

## Categories

**Grammar.** Errors in grammar, spelling, punctuation, agreement, tense, word choice that is plainly wrong. Give the correction and the rule behind it in one or two sentences, so the user learns the rule, not just the fix.

**Length.** Sentences or passages that are too long or convoluted: stacked clauses, nested qualifiers, the main point buried at the end, several ideas in one sentence. Name what makes it hard to follow (e.g. "three subordinate clauses before the verb"). Point only.

**Clarity.** Places where the reader cannot tell what is meant: ambiguous references ("this", "it" with two candidates), undefined terms, missing steps in the argument, vague claims. Say what a reader would be unsure about. Point only.

**Perception.** Places where the reader is likely to take the text differently than the writer means it: a request that reads as an order, curtness that reads as annoyance, hedging that reads as insecurity, a joke or irony that can land as a jab, blame implied by phrasing ("as I already said"), missing acknowledgement of the reader's effort or situation. Name the likely reading and what in the wording triggers it. Point only.

Also judge the text as a whole: how this reader will probably feel after reading it, and what they will think of the writer (e.g. "friendly but vague; the customer may feel brushed off"). Give that overall read in one or two sentences, even when there are no Perception findings.

For Length, Clarity and Perception, the finding ends at the diagnosis: what and why. A suggested wording, an example sentence, or a "try instead" is a solution, and solutions for these three categories wait until the user asks for one. When they ask, help with exactly the finding they asked about.

## Format

Open with the audience in one line, so the user can correct it, then the overall read. For a revision, follow with the earlier findings, each marked resolved or still present. Then the new findings, grouped by category, in text order.

When the same **topic** (see Progress log) occurs more than once, report it as one **pattern**: explain once, then list every instance. The user sees every mistake but learns one rule per pattern.

```
Audience: engineering team, internal Slack update
Overall read: …

### Grammar
1. Subject-verb agreement ×2 — rule: …
   - "…quoted passage…" → "…correction…"
   - "…quoted passage…" → "…correction…"
2. "…quoted passage…"
   → correction: "…" — rule: …

### Length
1. "…quoted passage…"
   → why it is hard to follow: …

### Clarity
1. "…quoted passage…"
   → what the reader cannot tell: …

### Perception
1. "…quoted passage…"
   → likely reading: … — triggered by: …
```

Leave out a category that has no findings. Write the feedback in the language the user wrote their request in.

## Progress log

`~/.claude/writing-log.md` records every review and finding so the `writing-lesson` skill can teach recurring topics and measure progress. Create the file if it is missing; only ever append.

One review line per review, with the word count of the reviewed text, so progress is measured as findings per 1,000 words rather than raw counts:

```
- 2026-12-03 | en | review | 340 words
```

One line per finding instance (a pattern with 3 instances is 3 lines):

```
- 2026-12-03 | en | grammar | subject-verb agreement | "the list of items are"
```

Fields: date, language of the reviewed text (ISO code: `en`, `de`, …; this can differ from the language you answer in), category (`grammar`, `length`, `clarity`, `perception`), **topic** (always an English label), short quote. The topic is a reusable label for the underlying concept, not the specific instance ("ambiguous pronoun reference", not "unclear 'it' in paragraph 2"). Before inventing a topic, check the existing topics for that language in the log and reuse one that fits, so repeat mistakes count toward the same topic.

A revision is logged like any review: its word count and every finding present in it, including ones still present from the earlier version. Each review is a snapshot, which keeps findings per 1,000 words honest.
