# claude-toolkit

Skills and agents I use in Claude Code cloud sessions.

- `.claude/skills/<name>/SKILL.md`: skills I've kept
- `.claude/agents/<name>.md`: agents I've kept
- `.claude/settings.json`: plugins I'm trying out

## Trying a plugin

In `.claude/settings.json`, set one entry under `enabledPlugins` to `true` and the
others to `false`, push, then start a new session with this repository selected.

This only works in local Claude Code. Cloud sessions don't add the marketplaces a
repository declares, so to use a skill there, keep it (below) or add its plugin at
claude.ai/customize/plugins.

| Plugin | Source | Start with |
|---|---|---|
| `mattpocock-skills` | [mattpocock/skills](https://github.com/mattpocock/skills) | `/mattpocock-skills:grill-me` |
| `agent-skills` | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `/agent-skills:spec` |
| `pstack` | [cursor/plugins](https://github.com/cursor/plugins/tree/main/harness/pstack/claude-code) | `/pstack:setup-pstack` |

## Keeping a skill

Copy its whole folder into `.claude/skills/`, and note the source and licence below.

| Skill or agent | Source | Licence |
|---|---|---|
| `grill-me` (start with `/grill-me`; needs `grilling`) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/productivity/grill-me) | MIT |
| `grilling` | [mattpocock/skills](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/productivity/grilling) | MIT |
