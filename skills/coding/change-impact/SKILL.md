---
name: change-impact
description: >
  Describes what a code change does to behaviour and its blast radius: who notices, and which entry
  points, consumers and domain rules it reaches. Use when asked about the impact or blast radius of
  a branch, a PR, or a planned change to a symbol, endpoint, type or table.
---

# Change impact

Two answers about one change, plus a third when it reshapes the model:

- **Behaviour**: what each actor (a user role, a client, another service, the system itself) does
  or sees differently afterwards, in domain words, before → after.
- **Blast radius**: everything outside the diff that reaches the changed code: entry points,
  consumers in other stacks, events, schedules and data.
- **Domain model**: when tables, relations or states change: what changed, why, and a diagram.

You read and report; the code stays as it is. A wrong claim costs more than a missing one, so mark
what you could not trace as **unverified**.

When you run as a subagent, nobody can answer a question. Every point where this skill says "ask"
becomes an **assumption** instead: take the most likely answer, carry on, and list it under
**Unverified** with what it rests on.

## Input

One of:

- a **diff range**. Take the base from the caller, else from the open PR
  (`gh pr view --json baseRefName`), else ask. As a subagent, assume the repo's default branch and
  say so in the first line of your output, since every finding depends on it.
- a list of **symbols or files** someone plans to change. Then there is no before → after yet:
  give the blast radius, and for behaviour, the documented rules those symbols carry.

Read files at the head (`git show <head>:<path>`, or the worktree the caller names), and
`git diff <base>...<head>` for what changed. The three dots diff from the merge-base; two dots would
show commits the base gained since the branch was cut as if the branch reverted them.

Find the repo's **domain docs** once, up front: a glossary (`CONTEXT.md`, `GLOSSARY.md`), ADRs, or
docs on entities, state machines and business rules (often under `docs/`). Use their terms
throughout. When there are none, use the names the code and UI use.

## 1. Behaviour

Group by actor. For each changed behaviour, write one line: **before → after**, in domain words,
with class or column names only as a supplement.

Hunt the quiet changes, not just the headline: a changed condition or default, a new or removed
enum case, a fee, threshold, limit or deadline, a state transition allowed or blocked, a mail,
notification or push sent to someone new (or no longer sent), a job that runs at a different time,
a translation that changes meaning.

When domain docs exist, check each line against them:

- name the state machine, rule or invariant the change touches, with its file and heading;
- when the change contradicts the doc, flag it under **Risks**.

A pure refactor gets **No behaviour change**, after you have checked the list above.

Done when every changed file holding runtime code, config, routes, translations or schema is either
behind a behaviour line or confirmed behaviour-neutral.

## 2. Blast radius

Start from each changed **public** symbol (function, class, public method, route, event, enum case,
shared type, config key, table) and follow it to its callers, then on to the **entry point** each
caller ends in: an HTTP route, a UI screen, a CLI command, a scheduled job, a queue consumer, a
webhook. Stop at entry points; record the path, not every hop.

| Changed | Where its reach shows |
|---|---|
| function, class or public method | its callers, followed to their entry points |
| route or handler | which API surface and clients use it; is the API spec or client SDK updated? |
| type shared with another stack (generated, or copied by hand) | its uses in the other stack, by screen or module; are generated types regenerated? |
| event, message, notification, mail | its subscribers or listeners, and who receives it |
| job, command, scheduled task | where it is dispatched or scheduled, and how often |
| ORM model, scope, hook | every query through it; save hooks fire on every write |
| migration | the table and its size in production (unverified unless you can see it) |
| feature flag | the flag key; who has it on usually lives outside the repo, so mark rollout unverified |
| translation strings | every locale or market that shows the string |

For each entry point, note whether a test in the diff exercises it.

Done when every changed public symbol has its entry points or "no callers outside the diff".

## 3. Domain model

Skip this step unless the diff changes the model's shape:

- a migration (table, column, index, foreign key, unique constraint);
- a relation, cast or scope on a persisted model;
- a case of an enum that carries state (`…Status`, `…State`), or a transition that is newly allowed
  or blocked;
- which aggregate or module owns a record.

For each change, give:

- **What**: in domain words first, then the table or class: "an order can now have several
  shipments (`shipments.order_id`, was unique)".
- **Why**: from the PR body, the linked ticket, the commit messages or a code comment, with the
  source named. When none of them says, write "why: unverified"; take intent only from a source.
- **Existing data**: what happens to rows that already exist: default, backfill, nullable, or
  invalid until a job runs.

Draw the change in Mermaid:

- a **state change** as `stateDiagram-v2`. When the domain docs already draw that machine, copy
  their diagram and change it, so the states keep their names. Mark new states and transitions with
  a class and list removed ones under the diagram:

  ```mermaid
  stateDiagram-v2
      classDef added fill:#d3f9d8,stroke:#2b8a3e
      placed --> paid: customer pays
      placed --> on_hold: support parks it
      on_hold --> paid: customer pays
      class on_hold added
  ```

- a **schema or relation change** as `erDiagram`, limited to the changed tables and their direct
  neighbours. Mark changed columns in the attribute comment (`"new"`, `"was not null"`) and list
  dropped ones under the diagram:

  ```mermaid
  erDiagram
      orders ||--o{ shipments : "has (was: one)"
      shipments {
          bigint order_id FK "was unique"
          timestamp delivered_at "new, nullable"
      }
  ```

Draw the state after the change only; the markings carry the before. Keep code-shape visuals (call
trees, file trees, `diff` blocks) as text, since Mermaid cannot show added and removed lines.

Done when every change in the list above has its what, why (or "unverified") and existing-data line,
and at most one diagram per state machine or group of related tables.

## Output

Lead with two lines that stand on their own for someone who has not opened the code:

```
**Behaviour:** <the most important before → after, per actor; "No behaviour change" for a refactor>
**Blast radius:** <entry points and consumers in a few words, e.g. "public API v2 orders endpoint,
  admin order screen, 2 queued jobs; checkout untouched">
```

Then the detail, for whoever asks:

- **Behaviour**: every before → after line, with the domain-doc rule it touches.
- **Blast radius**: per entry point, the path from the changed symbol, and tested yes/no.
- **Domain model**: only when step 3 applied: the what / why / existing-data lines and the
  diagram.
- **Risks**: reach without a safety net: an untested entry point the behaviour change hits, an API
  change without a spec update, a shared type without regenerated consumers, a doc the change
  contradicts, a migration on a large table. Use the caller's finding format when it gives one.
- **Unverified**: what you could not trace, and why.

The `write-pr-description` skill says which of these go into a PR body.
