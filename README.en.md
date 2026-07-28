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
in one command (no clone). Works with Cursor, Claude Code, and other agents:

```bash
# Global install (all projects)
npx skills add zjkal/webman-skill -g

# Project-only install
npx skills add zjkal/webman-skill

# Non-interactive install for a specific agent
npx skills add zjkal/webman-skill -g -a cursor -y
npx skills add zjkal/webman-skill -g -a claude-code -y
```

Browse the skill at [skills.sh](https://skills.sh/zjkal/webman-skill).

### Manual install (fallback)

```bash
# Cursor — personal skill
git clone https://github.com/zjkal/webman-skill ~/.cursor/skills/webman

# Cursor — project skill
git clone https://github.com/zjkal/webman-skill .cursor/skills/webman

# Claude Code
git clone https://github.com/zjkal/webman-skill ~/.claude/skills/webman
```

Windows (PowerShell):

```powershell
git clone https://github.com/zjkal/webman-skill "$env:USERPROFILE\.cursor\skills\webman"
```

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
