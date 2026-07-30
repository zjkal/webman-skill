# webman-skill

[简体中文](README.md) | English

An Agent Skill for AI coding assistants (Cursor, Claude Code, and other tools
that support Agent Skills) focused on the **webman** framework.

## Coverage

| File | Topic |
|---|---|
| `SKILL.md` | Core mental model, layout, commands, Do/Don't cheatsheet |
| `references/routing-controller.md` | Routes, controllers, Request/Response, Session, validation, exception handler |
| `references/middleware.md` | Onion middleware, auth, CORS, route middleware args |
| `references/database-redis.md` | illuminate/database, Eloquent, transactions, pagination, Redis, cache, pools |
| `references/custom-process.md` | Custom processes, WebSocket/TCP, Timer, Crontab, queues, IPC push |
| `references/coroutine.md` | webman v2 coroutines: eventLoop drivers, Context, concurrency, pool rules |
| `references/memory-lifecycle.md` | Lifecycle, four leak sources, state pollution, reload scope |
| `references/plugin.md` | Library plugins vs application plugins |

Progressive disclosure: assistants load the short `SKILL.md` by default and
open the matching `references/` doc only when needed.

> Note: Skill body (`SKILL.md` and `references/`) is in English for reliable
> model execution; the `description` keeps Chinese trigger phrases (e.g.
> 常驻内存 PHP, 协程 PHP).

## Install

Recommended: install with the [skills CLI](https://github.com/vercel-labs/skills)
in one command (no clone). Works with Cursor, Claude Code, Codex, OpenCode,
GitHub Copilot, and [70+ agents](https://github.com/vercel-labs/skills#supported-agents):

```bash
# Global install (all projects; CLI detects installed agents)
npx skills add zjkal/webman-skill -g

# Project-only install
npx skills add zjkal/webman-skill

# Non-interactive install for a specific agent (pass -a more than once)
npx skills add zjkal/webman-skill -g -a claude-code -y
npx skills add zjkal/webman-skill -g -a codex -y
npx skills add zjkal/webman-skill -g -a cursor -y
npx skills add zjkal/webman-skill -g -a opencode -y
npx skills add zjkal/webman-skill -g -a github-copilot -y
npx skills add zjkal/webman-skill -g -a gemini-cli -y
npx skills add zjkal/webman-skill -g -a windsurf -y
npx skills add zjkal/webman-skill -g -a cline -y
npx skills add zjkal/webman-skill -g -a trae -y
npx skills add zjkal/webman-skill -g -a continue -y

# Install to multiple agents at once
npx skills add zjkal/webman-skill -g -a cursor -a claude-code -a codex -y
```

Browse the skill at [skills.sh](https://skills.sh/zjkal/webman-skill).

### Manual install (fallback)

Clone into the target agent's skills directory (folder name is the skill name
`webman`):

| Agent | `--agent` | Global path | Project path |
|---|---|---|---|
| Cursor | `cursor` | `~/.cursor/skills/webman` | `.agents/skills/webman` |
| Claude Code | `claude-code` | `~/.claude/skills/webman` | `.claude/skills/webman` |
| Codex | `codex` | `~/.codex/skills/webman` | `.agents/skills/webman` |
| OpenCode | `opencode` | `~/.config/opencode/skills/webman` | `.agents/skills/webman` |
| GitHub Copilot | `github-copilot` | `~/.copilot/skills/webman` | `.agents/skills/webman` |
| Gemini CLI | `gemini-cli` | `~/.gemini/skills/webman` | `.agents/skills/webman` |
| Windsurf | `windsurf` | `~/.codeium/windsurf/skills/webman` | `.windsurf/skills/webman` |
| Cline | `cline` | `~/.agents/skills/webman` | `.agents/skills/webman` |
| Trae | `trae` | `~/.trae/skills/webman` | `.trae/skills/webman` |
| Continue | `continue` | `~/.continue/skills/webman` | `.continue/skills/webman` |
| Amp / Universal | `amp` / `universal` | `~/.config/agents/skills/webman` | `.agents/skills/webman` |

```bash

# Example: Claude Code (global)
git clone https://github.com/zjkal/webman-skill ~/.claude/skills/webman

# Example: Codex (global)
git clone https://github.com/zjkal/webman-skill ~/.codex/skills/webman

# Example: Cursor (global)
git clone https://github.com/zjkal/webman-skill ~/.cursor/skills/webman

# Example: OpenCode (global)
git clone https://github.com/zjkal/webman-skill ~/.config/opencode/skills/webman

# Example: GitHub Copilot (global)
git clone https://github.com/zjkal/webman-skill ~/.copilot/skills/webman

# Example: project scope (shared by Cursor / Codex / Copilot / Gemini CLI, etc.)
git clone https://github.com/zjkal/webman-skill .agents/skills/webman
```

Windows (PowerShell) examples:

```powershell
git clone https://github.com/zjkal/webman-skill "$env:USERPROFILE\.cursor\skills\webman"
git clone https://github.com/zjkal/webman-skill "$env:USERPROFILE\.claude\skills\webman"
git clone https://github.com/zjkal/webman-skill "$env:USERPROFILE\.codex\skills\webman"
```

Full agent list and paths: [skills CLI Supported Agents](https://github.com/vercel-labs/skills#supported-agents).

No extra config. The skill applies when the conversation involves webman /
workerman / long-lived PHP (and Chinese triggers such as 常驻内存 PHP). In
Cursor you can also invoke it explicitly with `@webman` or `/webman`.

## Compatible versions

- webman 1.5+ / 2.x (coroutine sections are 2.x only)
- PHP 8.0+ (v2 needs 8.1+)
- DB examples use `webman/database` (illuminate); think-orm notes included

## Layout

```
webman-skill/
├── SKILL.md              # Skill entry (frontmatter metadata)
├── references/           # Deep topic refs, loaded on demand
│   ├── routing-controller.md
│   ├── middleware.md
│   ├── database-redis.md
│   ├── custom-process.md
│   ├── coroutine.md
│   ├── memory-lifecycle.md
│   └── plugin.md
├── README.md             # 简体中文 (default)
├── README.en.md          # English
└── LICENSE
```

## Contributing

PRs welcome:

1. Keep `SKILL.md` lean (under ~500 lines); put depth in `references/`.
2. Examples use `declare(strict_types=1)` and official webman APIs.
3. When adding a topic, link it from the References section in `SKILL.md`
   (one level deep).
4. Keep `README.md` and `README.en.md` in sync.

## License

[MIT](LICENSE)
