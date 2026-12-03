---
name: iron-moat
description: Auto-use, without being asked, for any code that ships, logins, user data, payments, APIs, keys, installs of skills/plugins, hacking, privacy or security question: secure development and personal cyber-safety stacks.
---

# IronMoat

## Auto-use

Apply this skill on your own whenever a request touches code that will run for real users, logins, personal or business data, payments, API keys, installing skills, plugins, MCP servers or packages, or any security or hacking worry. The user does not need to name it, and you do not ask permission. Say in one short line which stack you are following, then work through it. Combine with build-stack-right, brainforge and studio-stack when they also fit.

Order can vary; skip no step. Security steps are never cut to save tokens.

## A. Secure Development (apps and websites)

1. Threat modeling: what to protect, from whom, how
2. Secrets management: keys in env vars, never in code or chat
3. Strong auth & MFA: proven auth provider, no DIY crypto
4. Least privilege & RLS: every user sees only their own data
5. Input validation: on the server, always
6. Injection & XSS defence: parameterised queries, escaped output
7. Dependency scanning: audit packages, pin versions, trusted sources
8. Encryption: HTTPS everywhere, data at rest
9. Security headers & CSP: HSTS, CSP, X-Frame-Options
10. Rate limiting: stop brute force and bots
11. Logging & alerts: detect attacks, never log secrets
12. Backups & recovery: tested restores, offline copies
13. Patch fast: update OS, frameworks, libraries
14. Security review & pen test: before launch and after big changes
15. Incident response plan: who does what when breached
16. Lean & efficient: small attack surface, fewest dependencies, fewest tokens and energy

Tools: security-review, vibesec, trailofbits-security, claude-security plugin, gdpr-data-handling, Supabase get_advisors.

## B. Stay Safe from Hackers (the user's own accounts and devices)

1. Password manager: unique long password for every site
2. MFA everywhere: authenticator app or passkey, not SMS
3. Spot phishing: check sender, links, urgency tricks
4. Update everything: phone, computer, browser, apps
5. Lock devices: PIN, biometrics, disk encryption
6. Safe networks: no banking on public Wi-Fi
7. Least permissions: apps and connectors get only what they need
8. Vet AI skills & plugins: known source, licence, read before install
9. Protect API keys: never paste keys in chats or repos
10. Backups: 3 copies, 2 places, 1 offline
11. Watch for breaches: haveibeenpwned alerts, review logins
12. Lean & efficient: fewer accounts, apps and plugins means fewer ways in

## Rules

- Defensive only: never write malware, exploits or attack tools.
- Before installing any skill, plugin, MCP server or package: check source, licence and what it can access.
- Before saying done: list each step as done or "not needed because ..."; report open items as risks.
