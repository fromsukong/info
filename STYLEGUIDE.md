# FromSukong.com Style Guide

The single source of truth for how every page on fromsukong.com looks and is
built. If a new page or component deviates from this document, either fix the
page or update this document — never let them drift.

> **2026-09-27 — one design language.** The site is now unified: home, demo,
> about, blog and post pages all render through `SiteLayout.astro` with the
> same tokens, nav, footer and type scale (the landing v4 "excited.live"
> language). The old Astryx/React stack and the Strava-style white pages are
> gone. The old standalone `/road-to-85kg` tracker was deleted on
> 2026-11-12 (recoverable from git history).

> **2026-11-12 — Thai only.** All user-facing copy is Thai (`<html lang="th">`,
> `og:locale th_TH`). Don't add English UI strings or a language switcher; new
> copy is written in Thai. Thai type rules live at the end of `site.css`
> (no letter-spacing, taller line-height). The About page is a timeline driven
> by the `TIMELINE` array in `pages/about.astro`; the footer no longer has a
> "Save my contact" button. The About copy is professional-only (full-time
> engineer, AI factory / agents memory, AI financial planning) — no personal
> info (birthplace, family, weight, graduation); the `/road-to-85kg` page is gone and not
> linked from About/Home.

> **2026-12-14 — creator profile, OpenRetire tokens.** The site no longer sells
> AI-automation services: Fastwork is gone everywhere (nav CTA, footer, schema,
> llms files, blog CTAs, the `/services` redirect, `FASTWORK_URL`). The persona is
> now the owner's own line: *"I always ask questions and try to do the thing —
> is it possible to…?"* (Thai hero: 「เป็นไปได้ไหม…?」). Home = hero + profile
> card + latest post + experiments (numbers first) + follow row; the animated
> sales Showcase and the Aurora background are deleted. Colours/type/radii now
> follow the OpenRetire (Trajectonomics brand) light theme — cream `#faf7f0`,
> stone ink, `#c2410c` accent, IBM Plex Sans Thai + Aleo (Latin display only),
> small radii, bordered flat cards instead of halo shadows. Nav CTA is now
> "ติดตามผม" → YouTube. About/portfolio facts (top-5 contributor, +20%, 30+
> pieces overnight, opensource finance planner) stay — they are the proof
> behind the content, stated with the same numbers.

## Design language

Light, warm, minimal — the OpenRetire light theme. Cream canvas, stone ink,
one burnt-orange accent. Flat white cards with hairline borders (no halo
shadows), small radii. Friendly, not corporate.

### Tokens — `src/styles/tokens.css` (single source of truth)

Values mirror the Trajectonomics brand light theme (`--ds-*` roles:
background cream50, card white, muted cream100, border cream200, foreground/
primary stone900, muted-foreground stone600, accent orange700):

| Token           | Value      | Use                                        |
| --------------- | ---------- | ------------------------------------------ |
| `--canvas`      | `#faf7f0`  | Page background (all unified pages)        |
| `--white`       | `#ffffff`  | Cards, drawer, nav pill                    |
| `--muted`       | `#f3eee3`  | Quiet fills, hover grounds                 |
| `--ghost`       | `#e4dccb`  | Borders, hairlines, code chips             |
| `--ink`         | `#1c1917`  | Primary text, dark footer bg, primary btn  |
| `--charcoal`    | `#292524`  | Body copy                                  |
| `--slate`       | `#57534e`  | Secondary text, labels                     |
| `--dust`        | `#a8a29e`  | Tertiary text, disabled, arrows            |
| `--orange`      | `#c2410c`  | THE accent — links, dots, chips, highlights|
| `--orange-light`| `#ea580c`  | Hover accents on dark surfaces             |
| `--orange-soft` | `#fff7ed`  | Tag-chip fill                              |

Radii: buttons `10px`, cards `12px`, panels `16px`, chips `999px`.
Borders: `1px solid var(--ghost)` on cards; shadows are near-flat
(`--shadow-card` / `--shadow-halo` / `--shadow-nav`).
Layout: `--content-max: 1200px`, `--page-max: 720px` (reading column),
`--gutter: 24px`.

**Rule:** never hardcode a hex value in a page/component when a token exists.
Change the token, not the usage.

### Typography

- **IBM Plex Sans Thai** (400-700) for everything — the OpenRetire `--font-sans`
  stack (with Noto Sans Thai as a named fallback). Loaded via the Google Fonts
  link in `SiteLayout` (and hard-coded in the static `public/404.html`).
- **Aleo** (serif, Latin only) for the wordmark and big Latin numbers
  (`.exp-num`) — Thai glyphs fall back to the sans stack, never serif.
- System monospace stack for code (`.prose code`), not a webfont.
- Display sizes clamp: hero `clamp(40px, 5.4vw, 70px)`, page title
  `clamp(32px, 4.6vw, 52px)`, post title `clamp(30px, 4vw, 44px)`.
- Letter-spacing is tight/slightly negative on big titles (`-0.02em`).

### Layout system

- Every unified page = `SiteLayout` shell: **nav pill (sticky)** → page content
  → **dark rounded footer** → consent banner.
- Subpage headers use `.page-head`: centered, `.eyebrow` (orange dot + 12px
  uppercase label) → `.page-title` → `.page-sub`.
- Content widths: prose/reading `--page-max` (720px), card lists 720px,
  footer/nav `--content-max` (1200px).
- Cards: white, `12px` radius, `1px solid var(--ghost)`, gap `14px`. Hover = lift
  + orange arrow/accent, no glow.
- Nav responsive: >860px = wordmark + Blog/About + follow CTA (no avatar in the
  nav); ≤860px a menu button appears left of the wordmark (drawer:
  Blog/About + CTA).
  The current page is marked `aria-current="page"` + orange in both navs.

## Architecture — where everything lives

```
src/
├── config.ts                    # SITE url + SOCIALS (import, never re-declare)
├── layouts/
│   └── SiteLayout.astro         # THE shell: <head> (SEO, GA4 consent, fonts, favicons),
│                                # JSON-LD graph (Person + WebSite, unified), nav, slot,
│                                # footer, consent banner. All pages use it.
├── components/
│   ├── SiteNav.astro            # nav pill + mobile drawer (drawer script is:inline)
│   ├── SiteFooter.astro         # dark footer: closing question + Explore/Follow columns
│   ├── HeroDemo.astro           # home-only hero: eyebrow + "เป็นไปได้ไหม…?" + <HomeAbout/>
│   ├── HomeAbout.astro          # "about me" card (portrait left on laptop / top on phone) → /about
│   ├── LatestPost.astro         # home section: newest live post as one focal card (renders nothing if none)
│   ├── ConsentBanner.astro      # GA4 consent banner (localStorage: fs-consent)
├── styles/
│   ├── tokens.css               # design tokens (:root) — import FIRST
│   ├── site.css                 # reset + shared atoms (eyebrow, buttons), nav, footer,
│   │                            # page-head, cards, prose — every unified page
│   └── landing.css              # home only: .hero, .home-about card, latest/experiments/follow sections
├── pages/
│   ├── index.astro              # / — creator profile: SiteLayout + HeroDemo + LatestPost + experiments + follow
│   ├── about.astro              # /about — page head + info cards (content in frontmatter)
│   ├── blog/index.astro         # /blog — post cards
│   ├── blog/[...slug].astro     # /blog/<slug> — article + prose
└── content/blog/*.md            # blog posts (Astro content collection)
```

Deleted in the 2026-09-27 unification (recoverable from git history): all
`@astryxdesign/*` React components, `themes/`, `global.css`,
`light-overrides.css`, `BlogLayout.astro`, old `data.ts`/`infoContent.ts`,
unused assets (`doink.png`, `blog.png`, `exl-logo-mark.png`, `fastwork*`,
`gotopamaet.jpeg`, `ig-dm.png`, `road85-icon.png`).

### Rules

1. New page? Render through `SiteLayout` — never hand-write a `<head>`, nav,
   footer or consent block again.
2. Styles: reuse `.eyebrow`, `.btn-ink` and the
   `.post-card` / `.info-card` patterns from `site.css`. New page-specific CSS
   should be small; put truly shared things in `site.css`, home-only in
   `landing.css`, and never add a 4th stylesheet.
3. Page-specific JSON-LD: pass `jsonLd` prop to SiteLayout (extra graph nodes
   referencing `@id: https://fromsukong.com/#person`). The Person + WebSite
   nodes live in SiteLayout — edit them THERE, not per page.
4. Theme-color is `#faf7f0` on every unified page (matches the cream canvas).
5. Unified pages navigate via the nav
   pill (brand → home, links, drawer on mobile).
6. Don't add React/Astryx back. Stack is Astro + static HTML/CSS, that's it.
7. Don't hardcode social URLs — `import { SOCIALS } from '../config'`
   (or `'../../config'` from pages/blog). There is no hiring/Fastwork CTA
   anywhere on the site since 2026-12-14; don't re-add one.
8. Privacy: NO phone number or email anywhere on the site (JSON-LD, vCard,
   footer, copy, llms files). Contact goes through the social links.
9. AI/SEO: `/llms.txt` + `/llms-full.txt` are build-time endpoints
   (`src/pages/llms*.txt.ts`, shared copy in `src/llms-profile.ts`, live posts
   only via `isPostLive`). `public/robots.txt` allows AI crawlers explicitly.
   If the profile narrative changes, update `src/llms-profile.ts` and the
   Person node in SiteLayout together.

## Pages inventory (2026-09-27)

| Page | File | Notes |
| --- | --- | --- |
| `/` | `pages/index.astro` + `HeroDemo` (+ `HomeAbout`) + `LatestPost` | Creator profile: 「เป็นไปได้ไหม…?」 hero with about card, latest post focal card, experiments with their numbers, follow row |
| `/about` | `pages/about.astro` | Page head + portrait + 3-step timeline (`TIMELINE`: day job / things built / next focus = content) + one principles card; copy = inline HTML strings in frontmatter |
| `/blog` | `pages/blog/index.astro` | Post cards (title, desc, date, arrow) |
| `/blog/<slug>` | `pages/blog/[...slug].astro` | Article; `.prose` styles handle Thai + English; orange tag chips |
| `404` | `public/404.html` | Static cream page (no build step) |

Nav: desktop = wordmark + Blog + About + "ติดตามผม" (→ YouTube); ≤860px = menu
button → drawer (Blog / About + follow CTA). Footer: "คำถามต่อไปของคุณคืออะไร?"
+ Explore (Blog / About / OpenRetire) + Follow (Instagram / TikTok / YouTube /
Threads / Facebook).

## Verification checklist (before deploy)

```sh
npm run build                      # must build 6 static pages, no React chunks
grep -c 'astryx\|react' dist/index.html        # expect 0
grep -rc '\*\*\*\*' dist/ || true              # expect no masked-token leaks
grep -rn '0622645246\|gmail\|mailto' dist src public   # AI/SEO checklist: expect nothing; also eyeball dist/llms.txt + dist/llms-full.txt (Thai OK, live posts only)
```

Headless verify + screenshots (Hermes chromium + puppeteer-core):

```sh
cd /opt/data/cache/shot
export LD_LIBRARY_PATH=/opt/data/cache/chromium-deps/root/usr/lib/aarch64-linux-gnu
export FONTCONFIG_PATH=/opt/data/cache/fonts/etc/fonts
export NODE_PATH=/opt/data/cache/shot/node_modules HOME=/opt/data/cache/shot/home
export CHROME=$(ls -d /opt/data/tools/chromium-*/chrome-linux/chrome | sort -V | tail -1)
python3 -m http.server 4399 --directory /opt/data/info/dist &   # serve dist
node verify-site.mjs               # 59 checks: styles, fonts, nav, drawer, JSON-LD, console
```

Then: send screenshots to Prame → wait for explicit go → push to `main` →
Cloudflare Pages (Git integration) builds + deploys → verify live with a
cache-busted curl. Never deploy without his go.

## History (why things are the way they are)

- **2026-09-27 — unification (this refactor).** One design language across
  home/demo/about/blog; `SiteLayout` shell kills 4 copies of the `<head>`;
  Astryx + React removed; dead SVG symbols + unused assets deleted; 404
  restyled; sitemap lastmods refreshed; fixed the corrupted JSON-LD phone
  (`+666****5246` → real number, it had leaked into production).
- **2026-09-26** — landing v4: akkari-style centered hero, tabbed animation
  demo, single Fastwork funnel, dark footer, mobile drawer.
- **2026-09-25** — first landing redesign (excited.live language, cream
  `#F3F0EE` + Sofia Sans, `#CF4500` orange) + `/demo` stub.
- **2026-08** — original link-in-bio clone (Astryx/React, white/Fustat
  Strava-style) + blog + road-to-85kg tracker.

- **2026-11-12 — `/demo` removed.** The stub page and its drawer link are gone
  (recoverable from git history).
- **2026-11-12 — home reshuffle.** The about card now sits in the hero
  (`HomeAbout`); the animated demo moved to its own `Showcase` section with a
  data-driven tab engine (`data-steps` / `data-loop`, see components list).
- **2026-12-14 — creator rewrite in OpenRetire style.** Persona shift from
  AI-automation freelancer (Fastwork funnel) to content creator ("เป็นไปได้ไหม…?
  แล้วลงมือทำให้เห็น"). Full OpenRetire light-theme tokens (cream `#faf7f0`,
  stone ink, `#c2410c`, IBM Plex Sans Thai + Aleo display, radii 10/12/16,
  bordered cards); Showcase + AuroraBackground deleted (recoverable from git);
  home now leads with the latest post and the experiments' numbers; Fastwork
  removed from nav/footer/schema/llms/blog CTAs/`/services` redirect;
  theme-color `#faf7f0`; OG image regenerated with the creator title.
