# claude-config

My personal, global [Claude Code](https://claude.com/claude-code) configuration: skills and sub-agents shaped to my own workflow.

## Layout

| Folder | Holds | Linked from |
|---|---|---|
| `skills/` | One folder per skill, each with a `SKILL.md` | `~/.claude/skills/<name>` |
| `agents/` | One `<name>.md` per sub-agent | `~/.claude/agents` |

The repository lives outside `~/.claude` and is linked into it with Windows junctions, so nothing else from `~/.claude` (credentials, history, sessions) can reach the repository. Edits here take effect in Claude Code at once.

Each skill gets its own junction rather than the whole `skills/` folder, because `~/.claude/skills/synced/` is managed by claude.ai sync and stays where it is.

```powershell
New-Item -ItemType Junction -Path "$HOME\.claude\agents" -Target "<repo>\agents"
New-Item -ItemType Junction -Path "$HOME\.claude\skills\<name>" -Target "<repo>\skills\<name>"
```

## Credits

Many skills here start from Matt Pocock's [skills](https://github.com/mattpocock/skills), released under the MIT License, and are reworked for my workflow. A skill derived from them keeps his copyright notice.
