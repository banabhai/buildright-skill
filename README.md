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

## More skills in this plugin

All four skills switch on automatically when a request matches. Installing the plugin installs all of them.

| Skill | Use it for | Steps |
|---|---|---|
| `build-stack-right` | Any app, website or coding project | 14 production layers |
| `brainforge` | How Claude works, project development, research | 13 / 14 / 12 |
| `studio-stack` | Product, UX/UI, graphic and motion design | 14 / 14 / 13 / 14 |
| `iron-moat` | Secure development, staying safe from hackers | 16 / 12 |

Each stack ends with **Lean & efficient**: fewest tokens and usage, least memory and energy.

Single-skill zips for upload to Claude.ai or ChatGPT are in [`dist/`](dist/). Step images are in [`assets/`](assets/).

<p>
<img src="assets/01-claude-mastery.png" width="30%"> <img src="assets/02-project-development.png" width="30%"> <img src="assets/03-research.png" width="30%">
<img src="assets/04-product-design.png" width="30%"> <img src="assets/05-ux-ui-design.png" width="30%"> <img src="assets/06-graphic-design.png" width="30%">
<img src="assets/07-motion-graphics.png" width="30%"> <img src="assets/08-secure-development.png" width="30%"> <img src="assets/09-personal-cyber-safety.png" width="30%">
</p>

## Install

Works on Claude (chat and Claude Code), ChatGPT (chat and Codex), and any agent that supports the open Agent Skills standard (Cursor, Gemini CLI, GitHub Copilot and more).

**Ready-made zips:** one per skill in [`dist/`](dist/) (each is one folder with `SKILL.md`).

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
Copy any folder from `skills/` into your agent's skills folder, e.g. `~/.claude/skills/` or `~/.codex/skills/`.

## License

MIT
