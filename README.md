# zskills

A collection of [Claude Code skills](https://docs.claude.com/en/docs/claude-code/skills), grouped by topic.

## Skills

### Writing

| Skill | Invoked | What it does |
|---|---|---|
| [`writing-feedback`](skills/writing/writing-feedback/SKILL.md) | Automatically, when you ask for feedback on your own text | Coaches instead of rewriting: flags grammar mistakes (with the rule), overly long or convoluted sentences, and unclear passages. It explains why each one is a problem, but only suggests new wording for length and clarity when you ask. Logs findings to track your progress. |
| [`writing-lesson`](skills/writing/writing-lesson/SKILL.md) | Manually, `/writing-lesson` | An interactive lesson on your most frequent mistakes from the log, in one language, with exercises built from your own sentences. |

Both skills share a progress log at `~/.claude/writing-log.md`. It stays on your machine and contains short quotes from the texts you had reviewed.

## Installation

As a Claude Code plugin (all skills):

```
/plugin install zskills --marketplace Berkham/zskills
```

Or pick single skills: copy (or symlink) their folders into `~/.claude/skills/` for all projects, or into a project's `.claude/skills/`:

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

Each skill lives in its own folder under a topic folder. Skill names are unique across topics, since Claude Code installs them into one flat directory. A new skill must also be listed under `skills` in [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json) to ship with the plugin.

## License

[MIT](LICENSE)
