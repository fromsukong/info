# fromsukong.com

Source for **fromsukong.com** — the FromSukong site (Thai only):

- `/` — Creator profile (hero “เป็นไปได้ไหม…?” + about card, latest post, experiments, follow row)
- `/about` — Supakone Kongprapan, who he is and what he's building (timeline)
- `/blog` + `/blog/<slug>` — writing (Thai)
- `/llms.txt` + `/llms-full.txt` — LLM-readable index / full text, generated at build from `src/pages/llms*.txt.ts` (+ `src/llms-profile.ts`); live blog posts are included automatically
- `/robots.txt` allows all crawlers incl. major AI bots; `/sitemap.xml` is generated

Privacy rule: no phone number or email on the site (JSON-LD, footer, copy).

## Stack

- **Astro 7** — static output, zero client frameworks (no React)
- Plain CSS + design tokens (`src/styles/tokens.css`)
- Hosted on **Cloudflare Pages** (project `info`), deployed from `main` by Cloudflare's Git integration

## Run locally

```sh
npm install
npm run dev            # http://localhost:4321
npm run build          # static site into dist/
npm run preview        # serve the production build
```

## Structure

```
src/
├── config.ts              # SITE url + SOCIALS — import, never re-declare
├── layouts/SiteLayout.astro   # the shell: <head>, SEO/JSON-LD, nav, footer, consent
├── components/            # SiteNav, SiteFooter, HeroDemo (+ HomeAbout), LatestPost, ConsentBanner
├── styles/                # tokens.css (tokens) · site.css (shared) · landing.css (home only)
├── pages/                 # index, about, blog/*
└── content/blog/*.md      # blog posts (Astro content collection)
public/                    # static assets, 404, redirects, sitemap, robots
```

## Where to change what

| I want to…                        | Edit                                              |
| --------------------------------- | ------------------------------------------------- |
| change colors / radii / shadows   | `src/styles/tokens.css`                           |
| change nav pill or drawer         | `src/components/SiteNav.astro` (+ `site.css`)     |
| change the footer                 | `src/components/SiteFooter.astro`                 |
| change the home hero or sections  | `src/components/HeroDemo.astro` / `src/pages/index.astro` (+ `landing.css`) |
| write a blog post                 | add `src/content/blog/<slug>.md` (title, description, pubDate, tags, draft) |
| edit About content                | `src/pages/about.astro` (TIMELINE in frontmatter) |
| change a social link              | `src/config.ts`                                   |
| page `<head>` / SEO / GA4         | `src/layouts/SiteLayout.astro`                    |

Full design rules and the verification checklist: **STYLEGUIDE.md**.

## Deploy

Automatic on push to `main` via Cloudflare Pages' Git integration (build command
`npm run build`, output dir `dist`, project `info`, custom domain `fromsukong.com`).
No GitHub Actions workflow — it was removed.

Manual alternative: `npx wrangler pages deploy dist --project-name=info`.

## AI agent setup (Cloudflare)

Configured for Cloudflare agent setup:

- **MCP servers** — `.opencode/opencode.json` (Code Mode API, docs, bindings, builds, observability).
- **Skills** — `npx skills add https://github.com/cloudflare/skills` installs into `.agents/` (gitignored); `skills-lock.json` pins versions.
- **Wrangler** — config in `wrangler.jsonc`.
