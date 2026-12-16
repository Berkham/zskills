---
name: write-commit-message
description: >
  Writes a git commit message in the Conventional Commits format. Use when committing, or when
  writing or rewording a commit message.
metadata:
  credits:
    - spec: Conventional Commits 1.0.0
      url: "https://www.conventionalcommits.org/en/v1.0.0/"
---

Write every change in the **imperative** mood, in the header, the body and any bullet list: the
message reads as an order to the codebase. Test each line by putting it after *"If applied, this
commit will …"*: `add retry to the upload client` passes, and so does every bullet in the body.
Reasons and facts about the code may use the present tense ("the token expires after an hour").

## Steps

1. **Read the change.** The message describes the **staged** changes (`git diff --staged`), and
   nothing else. When nothing is staged, tell the user and stop. Done when you can say why each
   staged file changed.
2. **Conventions.** Check what the repo already decides, and follow it where it is stricter than
   this skill:
   - a commitlint config (`commitlint.config.*`, `.commitlintrc*`, a `commitlint` key in
     `package.json`) or a commit section in `CONTRIBUTING.md`: allowed types, scopes, lengths;
   - the last 30 subjects (`git log --format=%s -30`): the scopes already in use.
3. **One change, one type.** When the staged changes need two types (a fix and an unrelated
   feature, say), tell the user and propose how to split the commit before writing anything.
4. **Write** the message in the [format](#format).
5. **Deliver.** Show the message in a fenced block. If the user asked you to commit, write it to a
   file and run `git commit -F <file>` (`git commit --amend -F <file>` to reword the last commit).

## Format

```
<type>[(<scope>)][!]: <description>

[body]

[footers]
```

### Header

- **Type**, lowercase:

  | Type | For |
  |---|---|
  | `feat` | a new capability for users or consumers of the code |
  | `fix` | a bug fix |
  | `perf` | faster or leaner, same behaviour |
  | `refactor` | restructured code, same behaviour |
  | `docs` | documentation only |
  | `test` | tests only |
  | `build` | build system, dependencies |
  | `ci` | CI configuration and scripts |
  | `style` | formatting, whitespace, no code meaning changed |
  | `chore` | maintenance that fits none of the above |
  | `revert` | undoing an earlier commit |

  Pick by what the change means for its users, not by the files it touches: a bug fix that adds a
  test is `fix`.
- **Scope**, optional: a noun in parentheses naming the area, such as `fix(parser):`. Reuse a scope
  from the log when one fits. Leave it out when the change spans several areas.
- **`!`** before the colon marks a breaking change; pair it with a `BREAKING CHANGE:` footer.
- **Description**: right after `: `, lowercase first word, no full stop at the end. The whole
  header fits in 72 characters, ideally 50. Name the change at the level a reader scanning the log
  needs: `fix(auth): refresh expired tokens before retrying`, rather than the file or function you
  edited.

### Body

Optional; leave it out when the header says everything. When present:

- one blank line after the header;
- explain **why** the change is made and what it changes in behaviour; the diff already shows how;
- wrap lines at 72 characters;
- use short paragraphs, or `-` bullets for several separate changes.

### Footers

One blank line after the body, one footer per line, in git trailer form (`Token: value`, with `-`
instead of spaces in the token):

- `BREAKING CHANGE: <what breaks and how to migrate>`: required for a breaking change, in capitals.
- `Refs: #123` or `Closes #123` for issues; use the tracker's own reference format.
- `Refs: <sha>` on a `revert`, naming the reverted commit.
- Trailers the user, the repo or your harness requires (`Co-Authored-By:`, `Signed-off-by:`) go
  last.

## Example

```
feat(api)!: return paginated results from the orders endpoint

Large accounts hit the response size limit when listing all orders at
once. Return 50 orders per page and a cursor for the next one.

- add `cursor` and `limit` query parameters
- return `next_cursor` in the response body

BREAKING CHANGE: GET /orders returns `{ items, next_cursor }` instead of
a bare array. Clients read `items` and follow `next_cursor` until it is
null.
Refs: #482
```
