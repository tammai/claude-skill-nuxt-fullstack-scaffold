# nuxt-fullstack-scaffold

A [Claude Code](https://claude.ai/code) skill that scaffolds a new Nuxt 4 fullstack project from [`tammai/nuxt-fullstack-template`](https://github.com/tammai/nuxt-fullstack-template).

## What it does

1. Clones the template with a clean git history
2. Sets project name in `package.json` and `wrangler.toml`
3. Prompts for theme — primary color, neutral color, component size (defaults: blue / slate / lg)
4. Prompts for Cloudflare resource IDs — D1 database ID and KV namespace ID (skippable)
5. Installs dependencies, runs typecheck + lint, makes initial commit
6. Asks what to work on first

## Template stack

| Layer | Package |
|-------|---------|
| Framework | Nuxt 4 |
| UI | Nuxt UI v4 (Tailwind v4) |
| State | Pinia + Pinia Colada |
| Utils | VueUse |
| Validation | Zod |
| Auth | nuxt-auth-utils (session-based, local + Google/GitHub OAuth) |
| Database | Drizzle ORM + Cloudflare D1 |
| KV | Cloudflare KV |
| Deploy | Cloudflare Pages |
| Testing | Vitest + Playwright |

## Install

```bash
npx skills add tammai/claude-skill-nuxt-fullstack-scaffold -g
```

Or manually — copy `SKILL.md` into `~/.claude/skills/nuxt-fullstack-scaffold/SKILL.md`.

## Usage

```
/nuxt-fullstack-scaffold my-app
```

Or just `/nuxt-fullstack-scaffold` and the skill will ask for the project name.
