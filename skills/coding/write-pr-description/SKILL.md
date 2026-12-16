---
name: write-pr-description
description: >
  Writes the description (body) of a pull request from the branch's changes. Use when writing,
  rewriting or updating a PR description.
metadata:
  credits:
    - skill: pr
      author: Matt Pocock
      url: "https://github.com/mattpocock/skills"
    - skill: show-me
      author: Dex Horthy
      organisation: Humanlayer
      url: "https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md"
---

Write for the **reviewer**: someone who knows the codebase but not this change, and has to decide
whether it is safe to merge.

## Steps

1. **Range.** Take the base branch from the open PR (`gh pr view --json baseRefName`), else from
   the user, else the repo's default branch. The description covers the commits in
   `<base>...HEAD` and nothing else. If the working tree has uncommitted changes, name them in your
   final message as not covered.
2. **Read the change.** Read the commit messages and the full diff. Done when you can say, for
   every changed file, why it changed.
3. **Context.** Collect what the repo already offers:
   - a ticket or issue reference in the branch name, the commits or the user's message;
   - a PR template (`.github/pull_request_template.md`, `.github/PULL_REQUEST_TEMPLATE/`, `docs/`):
     when there is one, its headings win, and the [sections](#sections) below fill them;
   - a glossary or domain docs (`CONTEXT.md`, `GLOSSARY.md`, `docs/`): name things in their terms.
4. **Impact.** Pick the path by what the diff changes:
   - **Tooling or docs only:** skip this step.
   - **Reach beyond the diff:** the diff changes something used outside it: an exported or
     public function or class, a route, a type shared with another stack, an event or message,
     the schema, a config key, a feature flag. Dispatch a subagent to run the `change-impact`
     skill on `<base>...HEAD` and return only its **Behaviour** and **Blast radius** lines, its
     **Domain model** section, its **Risks** and its **Unverified** list. Its tracing reads far
     more code than the body needs, and the subagent keeps that out of your context. The subagent
     cannot ask anyone anything, so give it what you already know: the base branch, the ticket,
     and the domain docs from step 3. Without a way to dispatch one, run the skill yourself. The
     result fills these places and nothing else:
     - its **Behaviour** line → the **Behaviour** line;
     - its **Domain model** section, when it has one → the **Domain model** line in one sentence,
       and its diagram as the Summary visual with its why line under it;
     - its **Blast radius** line → **Blast Radius**;
     - its **Risks** → the **Risks** line;
     - its **Unverified** list → your final message to the user, so they can check the
       assumptions.

     Its detail lists stay out of the body. When `change-impact` is not installed, search for the
     callers of each changed symbol yourself, follow them to their entry points, and mark
     **Blast Radius** `(unverified)`.
   - **Contained in the diff:** everything else, such as a fix inside one module. Write the four
     lines from the diff you read in step 2; **Blast Radius** names the entry points the changed
     code sits behind.
5. **Write** the body from the [template](#template).
6. **Deliver.** Show the body in a fenced `markdown` block. If the user asked you to put it on the
   PR, first read the current body (`gh pr view <n> --json body`). Carry over everything that is
   not one of the template's sections: notes from people, ticked checklists, text added by bots or
   CI. Keep it where it stood, and replace only the template's sections. Then write the merged
   body to a file and run `gh pr edit <n> --body-file <file>`. Done when nothing from the old body
   is lost unless your new version replaces it.

## Template

```markdown
<ticket or issue link, when there is one>

## Summary

**Behaviour:** <"No change", or before → after>

**Domain model:** <"No change", or the change in one line>

<visual>

## Evidence

- **Before:** <screenshot/output/failing test run>
  **After:** <screenshot/output/passing test run>

## Merge Danger

**Door:** <one-way or two-way>

<optional: description>

**Blast Radius:** <one line: entry points and consumers reached>

**Risks:** <"None", or potential ramifications of merge>
```

## Sections

Start each section with its content and keep prose brief.

### Summary

**Behaviour** is what a user, client or caller observes differently after the merge. **Domain
model** is a change to the entities, their relations, their states or the stored schema. Always
write both lines, so the reviewer never wonders whether one was left out: `No change` when nothing
changed there, `No change (tooling/docs only)` for a tooling- or docs-only PR.

Then add the smallest **visual** that makes the key point clear, next to the sentence it supports.
Keep only the calls, files, props, states and boundaries the reviewer needs to follow the change.
One visual is usual; a second is fine when the change has two distinct points.

- Logic or an algorithm as pseudocode:

  ```text
  on(save)
    if content is unchanged
      return cached result
    write new content
    return fresh result
  ```

- Runtime control flow as a call tree:

  ```text
  submitForm
    createSession
      persistPrompt
      launchAgent
    navigateToSession
  ```

- UI structure as a component tree, with the state and module boundaries that matter:

  ```text
  <SessionPage> (apps/example/src/routes/session.tsx)
    useSessionEvents()
    <SessionToolbar>
      <RunSkillButton> (packages/ui)
  ```

- File responsibilities or a broad refactor as a shallow file tree:

  ```text
  src/
  ├── commands/       # parses user actions
  ├── sessions/       # owns session state
  └── transport/      # sends API requests
  ```

- Interaction or data flow between components as a Mermaid `sequenceDiagram`; a state machine as
  `stateDiagram-v2`; a schema change as `erDiagram`.

- A `diff` of one of the shapes above when the point is what changes and the surrounding shape
  already exists. Match the diff to the shape of the topic:

  ```diff
   submitForm
     createSession
       persistPrompt
  +    expandSkillMention
       launchAgent
  -  navigateToSession
  +  navigateToSession
  +    subscribeToEvents
  ```

- The whole code block when most of it is new, or when omitted context would hide ownership or
  order.

### Evidence

A before and after that shows the change works. Every item is something you saw, with its source:

- **Screenshots** are the strongest, for visual changes, when the user supplies them or the
  environment can take them.
- **Execution** comes next: test results or console output. Name the exact test that failed before
  and passes now, in pseudocode. To get the output, run the tests that cover the change.
- **Committed snapshots** (visual regression, golden files): list the new or changed files, so the
  reviewer finds them in the diff.

When no evidence can be produced, write what would show the change works and that it is still
missing.

### Merge Danger

**Door:** a two-way door can be walked back by reverting the PR; a one-way door cannot. Destructive
migrations, data deletion, published APIs and sent messages are one-way doors. Use the optional
description to say what makes a one-way door irreversible.

**Blast Radius:** the entry points and consumers reached, in one line, from step 4. Think wide: consumers of an API, layout shift, mobile views, other services, scheduled jobs.

**Risks:** what could go wrong after the merge, or `None`. Always written, whichever path step 4
took.
