# buildright-skill

Build software right, from architecture to production.

**BuildStackRight** (`build-stack-right`) is an Agent Skill for Claude (chat and Claude Code). Whenever you build, plan or review an app, website or any coding project, it makes the agent consider all 14 production layers, not just "frontend + backend":

1. Frontend
2. APIs & backend logic
3. Database & storage
4. Auth & permissions
5. Hosting & deployment
6. Cloud & compute
7. CI/CD & version control
8. Security & RLS
9. Rate limiting
10. Caching & CDN
11. Load balancing & scaling
12. Error tracking & logs
13. Availability & recovery
14. Lean & efficient (fewest tokens and usage, least memory and energy)

The order is flexible. Each layer gets a decision or "not needed because ...", and any layer still open is reported as a risk before the work is called done.

## Install

Works on Claude (chat and Claude Code), ChatGPT (chat and Codex), and any agent that supports the open Agent Skills standard (Cursor, Gemini CLI, GitHub Copilot and more).

**Ready-made zip:** [`dist/build-stack-right.zip`](dist/build-stack-right.zip) (one folder with `SKILL.md`).

### Claude.ai (chat)
Download the zip, then Settings → Capabilities → Skills → Upload.

### Claude Code (plugin)
```
/plugin marketplace add banabhai/buildright-skill
/plugin install build-stack-right@buildright
```

### ChatGPT (chat)
Download the zip, then Skills → Create → Upload from your computer.

### Codex / ChatGPT desktop (plugin)
```
codex plugin marketplace add banabhai/buildright-skill
```
Then install **BuildStackRight** from the plugin directory (or `codex plugin add build-stack-right@buildright`).

### Other agents (Cursor, Gemini CLI, Copilot, ...)
```
npx skills add banabhai/buildright-skill
```

### Manual
Copy `skills/build-stack-right/` into your agent's skills folder, e.g. `~/.claude/skills/` or `~/.codex/skills/`.

## License

MIT
