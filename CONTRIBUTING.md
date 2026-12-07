# Contributing

Thanks for helping out. Bug reports, fixes to existing skills, and new skills are all welcome.

## Reporting a problem

Open an issue. Say which skill you used, what you asked Claude, what it did, and what you expected instead. If the skill wrote to the progress log, leave out any quotes you don't want to share.

## Changing a skill

1. Fork the repo and create a branch.
2. Edit the skill's `SKILL.md`.
3. Try the change in Claude Code before you open a PR. To test it, symlink the skill folder into `~/.claude/skills/` (see the [README](README.md#installation)) and run a few real prompts.
4. Open a PR against `main`. Describe what you changed, why, and how you tested it.

`main` is protected: every change goes through a PR and needs an approval before it can be merged.

## Adding a skill

Follow the layout in the [README](README.md#layout):

- Put the skill at `skills/<topic>/<skill-name>/SKILL.md`. Reuse an existing topic if one fits.
- Pick a name no other skill uses, in any topic.
- Add the skill's folder to `skills` in [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json), or the plugin won't include it.
- Add a row for it to the table in the [README](README.md#skills).

## License

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).
