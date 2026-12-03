# buildright-skill

Build software right, from architecture to production.

**stack-forge** is an Agent Skill for Claude (chat and Claude Code). Whenever you build, plan or review an app, website or any coding project, it makes the agent consider all 13 production layers, not just "frontend + backend":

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

The order is flexible. Each layer gets a decision or "not needed because ...", and any layer still open is reported as a risk before the work is called done.

## Install

**Claude Code (plugin):**

```
/plugin marketplace add banabhai/buildright-skill
/plugin install stack-forge@buildright
```

**Claude Code (skill file only):** copy `skills/stack-forge/` to `~/.claude/skills/stack-forge/`.

**Claude.ai (chat):** download `skills/stack-forge/`, zip the folder, then upload it under Settings → Capabilities → Skills.

**Other agents (Codex, Cursor, etc.):**

```
npx skills add banabhai/buildright-skill
```

## License

MIT
