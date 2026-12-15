# zhul-skills-public

Agent skills for Claude Code.

| Skill | What it does |
|---|---|
| `rqa` | Runs review, QA, simplify and security lanes as parallel report-only subagents, verifies every finding, and returns one ranked list of fixes. |
| `test-refine` | Makes a test suite earn its keep: fixes tests that cannot fail, removes tests that are not needed, adds only the missing ones. |
| `decision-triage` | Routes a coding task's decisions so only those needing human judgment reach the human, prepared and batched, without unnecessary stops. |

## Install

As a plugin (skills are invoked as `/zhul:rqa`, `/zhul:test-refine` and `/zhul:decision-triage`):

```
/plugin marketplace add jeancarlo-javier/zhul-skills-public
/plugin install zhul@zhul-skills-public
```

Or as plain skills:

```
git clone https://github.com/jeancarlo-javier/zhul-skills-public
ln -s "$PWD/zhul-skills-public/skills/rqa" ~/.claude/skills/rqa
ln -s "$PWD/zhul-skills-public/skills/test-refine" ~/.claude/skills/test-refine
ln -s "$PWD/zhul-skills-public/skills/decision-triage" ~/.claude/skills/decision-triage
```

## rqa

- Config: `~/.config/rqa/config.yml` if present, else the bundled `skills/rqa/config.yml`. Copy the bundled file to customize lanes, models and efforts.
- The `pony` lane loads `ponytail:ponytail-review` from the ponytail plugin; without it, drop that lane from the config or say "sin pony".
- The `qa` lane uses `/browse` for web UIs and `macos-computer-use` only for an explicit GUI pass, if you have them.

## License

MIT
