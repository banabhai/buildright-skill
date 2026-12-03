# buildright-skill

<p align="center"><img src="assets/cover.png" alt="BuildRight: build it right, every layer" width="100%"></p>

<p align="center">
<img src="https://img.shields.io/badge/license-MIT-green" alt="MIT">
<img src="https://img.shields.io/badge/Claude-chat%20%7C%20Code-D97757" alt="Claude">
<img src="https://img.shields.io/badge/ChatGPT-chat%20%7C%20Codex-10A37F" alt="ChatGPT">
<img src="https://img.shields.io/badge/Agent%20Skills-standard-blue" alt="Agent Skills">
<img src="https://img.shields.io/github/stars/banabhai/buildright-skill?style=social" alt="Stars">
</p>

<p align="center"><b>Install in one line</b> (Cursor, Gemini CLI, Copilot, Codex, Claude Code):<br>
<code>npx skills add banabhai/buildright-skill</code></p>

**Build software right, from first idea to secure, lean production.**

Four auto-activating Agent Skills that give Claude and ChatGPT a senior team's checklists. Ask for an app, a research report, a logo, a reel or a security check: the matching skill switches on by itself, walks every step, and reports anything still open as a risk. No step is skipped, and every stack ends with **Lean & efficient**: fewest tokens and usage, least memory and energy.

Works in Claude (chat and Claude Code), ChatGPT (chat, Codex and desktop), Cursor, Gemini CLI, GitHub Copilot and any agent that supports the open Agent Skills standard. MIT licensed.

## BuildStackRight: 14 production layers

Most projects stop at "frontend + backend". **BuildStackRight** (`build-stack-right`) makes the agent consider all 14 layers whenever it builds, plans or reviews an app, website or any code:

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

The order is flexible. Each layer gets a decision or "not needed because ...".

## All four skills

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

## Support

If these skills help you, please ⭐ the repo so others can find it. Issues and ideas for new stacks are welcome.

## License

MIT
