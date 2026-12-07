# zskills

A collection of [Claude Code skills](https://docs.claude.com/en/docs/claude-code/skills), grouped by topic.

## Skills

### Writing

| Skill | Invoked | What it does |
|---|---|---|
| [`writing-feedback`](skills/writing/writing-feedback/SKILL.md) | Automatically, when you ask for feedback on your own text | Flags grammar mistakes, long or convoluted sentences, unclear passages, and wording the reader may take the wrong way, and explains why each one is a problem. It corrects grammar and names the rule. It says how the text as a whole will likely come across. It suggests new wording for long, unclear or easily misread passages only when you ask. It writes every finding to the progress log. |
| [`writing-lesson`](skills/writing/writing-lesson/SKILL.md) | When you type `/writing-lesson` | Teaches one of your most frequent mistakes from the progress log, in one language. You practice by rewriting sentences from your own texts. |

Both skills share a progress log at `~/.claude/writing-log.md`. It stays on your machine and contains short quotes from the texts it reviewed.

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
```

## Layout

```
skills/<topic>/<skill-name>/SKILL.md
```

Each skill lives in its own folder under a topic folder. Skill names must be unique across topics, because Claude Code installs all skills into one flat directory. The plugin includes a skill only if [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json) lists it under `skills`.

## License

[MIT](LICENSE)
