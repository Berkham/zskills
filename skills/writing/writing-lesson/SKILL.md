---
name: writing-lesson
description: Teach a writing lesson on the user's recurring mistakes from the writing-feedback progress log.
disable-model-invocation: true
---

# Writing lesson

A short, interactive lesson on one topic in one language from `~/.claude/writing-log.md`, the log the `writing-feedback` skill keeps. The second field of each log line is the language of the text. The user learns by doing: you explain and set exercises, they write the answers.

## Steps

1. Read the log. If it is missing or empty, tell the user there is nothing to teach yet and stop.
2. Pick the language. If the user named one, use it. If the log holds only one, use that. Otherwise list the languages with their finding counts and let the user choose. From here on, use only log lines of that language.
3. Pick the topic. If the user named one, use it. Otherwise tally findings per topic, count only findings since that topic's last `lesson` line, and propose the three topics with the highest count, each with its count. Let the user choose.
4. Teach the concept as it works in the chosen language: the rule or principle, why it matters to a reader, and how to spot it in your own text. Use the user's own logged quotes as the examples. Explain in the language the user is talking to you in.
5. Set 3 exercises in the chosen language: the user's logged quotes first, then new sentences you write that contain the same problem. The user rewrites each one. Give feedback on each answer before moving to the next. Done when the user has attempted all three.
6. Append a lesson line to the log:
   ```
   - 2026-12-03 | en | lesson | subject-verb agreement | 3/3 exercises solved
   ```
7. Close with one line on progress, if there was a previous lesson on this topic: the topic's findings per 1,000 words before that lesson versus since. Words are the sum of `review` lines in each period; a period with no review lines has no rate yet, so say so instead.
