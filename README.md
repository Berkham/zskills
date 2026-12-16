# zskills

A collection of [Claude Code skills](https://docs.claude.com/en/docs/claude-code/skills), grouped by topic.

## Skills

### Writing

| Skill | Invoked | What it does |
|---|---|---|
| [`writing-feedback`](skills/writing/writing-feedback/SKILL.md) | Automatically, when you ask for feedback on your own text | Flags grammar mistakes, long or convoluted sentences, unclear passages, and wording the reader may take the wrong way, and explains why each one is a problem. It corrects grammar and names the rule. It says how the text as a whole will likely come across. It suggests new wording for long, unclear or easily misread passages only when you ask. It writes every finding to the progress log. |
| [`writing-lesson`](skills/writing/writing-lesson/SKILL.md) | When you type `/writing-lesson` | Teaches one of your most frequent mistakes from the progress log, in one language. You practice by rewriting sentences from your own texts. |

`writing-feedback` and `writing-lesson` share a progress log at `~/.claude/writing-log.md`. It stays on your machine and contains short quotes from the texts it reviewed.

### Coding

| Skill | Invoked | What it does |
|---|---|---|
| [`write-pr-description`](skills/coding/write-pr-description/SKILL.md) | Automatically, when you ask for a PR description | Writes a pull request body for the reviewer: behaviour and domain model changes with a diagram, before/after evidence, and merge danger (one-way or two-way door, blast radius, risks). Follows the repo's PR template when it has one. |
| [`change-impact`](skills/coding/change-impact/SKILL.md) | Automatically, when you ask what a branch, PR or planned change affects (its impact or blast radius) | Describes what a change does to behaviour, per actor, and its blast radius: the entry points, consumers and domain rules it reaches. Draws schema and state machine changes in Mermaid. `write-pr-description` uses it for PRs that reach beyond their own diff. |
| [`write-commit-message`](skills/coding/write-commit-message/SKILL.md) | Automatically, when you commit or ask for a commit message | Writes a commit message for the staged changes in the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) format, in the imperative throughout. Follows the repo's commitlint config and the scopes already in use. Proposes a split when the staged changes mix unrelated work. |

## Installation

Install all skills as a Claude Code plugin:

```
/plugin install zskills --marketplace Berkham/zskills
```

To install single skills, symlink their folders into `~/.claude/skills/` for all projects, or into a project's `.claude/skills/` for one project:

```sh
git clone https://github.com/Berkham/zskills.git
mkdir -p ~/.claude/skills
ln -s "$PWD/zskills/skills/writing/writing-feedback" ~/.claude/skills/
ln -s "$PWD/zskills/skills/writing/writing-lesson" ~/.claude/skills/
ln -s "$PWD/zskills/skills/coding/write-pr-description" ~/.claude/skills/
ln -s "$PWD/zskills/skills/coding/change-impact" ~/.claude/skills/
ln -s "$PWD/zskills/skills/coding/write-commit-message" ~/.claude/skills/
```

`write-pr-description` works better with `change-impact` linked too: it uses it to trace who a change reaches. Without it, it does a shorter search itself and marks the blast radius as unverified.

## Layout

```
skills/<topic>/<skill-name>/SKILL.md
```

Each skill lives in its own folder under a topic folder. Skill names must be unique across topics, because Claude Code installs all skills into one flat directory. The plugin includes a skill only if [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json) lists it under `skills`.

## License

[MIT](LICENSE)
