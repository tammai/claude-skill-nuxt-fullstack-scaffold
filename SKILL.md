---
name: nuxt-fullstack-scaffold
description: Scaffold a new Nuxt 4 fullstack project from tammai/nuxt-fullstack-template. Clones the repo, customises project name, theme, Cloudflare resource IDs, then asks what to work on first. Use when starting a new fullstack Nuxt project targeting Cloudflare Pages.
---

# Nuxt Fullstack Scaffold

Clone `tammai/nuxt-fullstack-template` and turn it into a new project.

## Steps

### 1. Get project name

If the user passed a name as args, use it. Otherwise ask:

> What should the project be called? (used as the directory name, package.json name, and wrangler.toml name)

Use kebab-case. Do not proceed without a name.

### 2. Clone and clean git history

```bash
git clone git@github.com:tammai/nuxt-fullstack-template.git <project-name>
cd <project-name>
rm -rf .git
git init
git branch -m main
```

### 3. Apply project name

Update these three files:

**`package.json`** — set `"name"` to the project name.

**`wrangler.toml`** — update:
- `name = "<project-name>"`
- `database_name = "<project-name>-db"`

**`progress.md`** — replace the last-updated date with today's date, clear the "Notes for Next Session" to reflect fresh start.

### 4. Ask for theme

Ask the user:

> Theme — pick values or press enter to keep the defaults (blue / slate / lg):
> - Primary color: blue | green | violet | rose | orange
> - Neutral color: slate | zinc | gray | stone
> - Component size: sm | md | lg | xl

If the user changes any value, update `app/app.config.ts`:

```ts
export default defineAppConfig({
  ui: {
    colors: {
      primary: '<primary>',
      neutral: '<neutral>'
    },
    theme: {
      defaultVariants: {
        size: '<size>'
      }
    }
  }
})
```

### 5. Ask for Cloudflare resource IDs

Ask the user:

> Cloudflare resource IDs (leave blank to keep placeholders and fill in later):
> - D1 database ID (from `wrangler d1 list` or the Cloudflare dashboard)
> - KV namespace ID (from `wrangler kv namespace list` or the dashboard)

If provided, update `wrangler.toml`:
- Replace `YOUR_D1_DATABASE_ID` with the real D1 database ID
- Replace `YOUR_KV_NAMESPACE_ID` with the real KV namespace ID

If left blank, leave the placeholders and remind the user to fill them before deploying.

### 6. Install dependencies

```bash
pnpm install
pnpm simple-git-hooks
```

### 7. Verify

```bash
pnpm typecheck
pnpm lint
```

If either fails, fix the error before continuing.

### 8. Initial commit

```bash
git add .
git commit -m "Initial project from nuxt-fullstack-template"
```

### 9. Ask what to work on first

Tell the user the project is ready, then ask:

> What would you like to work on first?
> - Schema design (define your DB tables in `server/database/schema.ts`)
> - Auth wiring (replace the hardcoded login check with a real DB lookup)
> - A new page or feature
> - Deploy setup (add real Cloudflare resource IDs, run `pnpm db:migrate`)

Then start working on whatever they pick.

## Notes

- Playwright browsers are NOT installed automatically — run `pnpm exec playwright install chromium` when you need E2E tests
- `devtools` is disabled in `nuxt.config.ts` by default — re-enable if needed after fixing the global `@nuxt/devtools` install
- The login endpoint (`server/api/auth/login.post.ts`) has a hardcoded credential check — this must be replaced with a real DB lookup before shipping
