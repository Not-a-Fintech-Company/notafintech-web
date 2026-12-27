# Deployment Guide

This site is built with [Astro](https://astro.build) + [Tailwind v4](https://tailwindcss.com) + [Preact](https://preactjs.com) and deployed to [Cloudflare Pages](https://pages.cloudflare.com).

## Prerequisites

- Node.js 26+ (the version in `.nvmrc` is recommended)
- npm
- A Cloudflare account (for production deployment)

## Local Development

```bash
npm install          # Install dependencies
npm run dev          # Start dev server at http://localhost:4321
npm run check        # Type-check Astro/TypeScript files
npm run build        # Build for production (output to dist/) with Pagefind indexing
npm run preview      # Preview the production build locally
```

The `npm run build` command chains `astro build && pagefind --site dist --output-subdir _pagefind`, which generates the site and then indexes all pages into `dist/_pagefind/` for the search modal.

## Project Structure

```
src/
├── layouts/             # Page-level templates (BaseLayout, Article, SectionIndex, Model, Tool)
├── components/
│   ├── layout/          # Site chrome (Header, Footer, MobileMenu)
│   ├── nav/             # In-content navigation (Breadcrumbs, Sidebar, Toc)
│   ├── ui/              # UI primitives (ThemeToggle, SearchModal, Prose, GoogleEmbed, GithubIcon)
│   ├── blocks/          # Content blocks (Hero, GuideCard, RoadmapGrid)
│   └── tools/           # Calculator islands (NumberField, ResultBlock, BreakdownRow, TermLoanCalculator)
├── content/
│   └── pages/           # All site content
│       ├── guides/      # Fintech guides (.md)
│       ├── models/      # Financial models (.mdx with Google Sheets embeds)
│       ├── docs/        # Policy documents (.md / .mdx)
│       ├── tools/       # Calculators (term-loan live; bank-account, credit-card coming soon)
│       ├── about.md
│       ├── license.md
│       └── resources.md
├── data/                # Navigation + roadmap data files
├── lib/                 # Pure utility modules (e.g., term-loan.ts math)
├── pages/               # Astro routes (index.astro home, [...slug].astro dynamic)
├── content.config.ts    # Content collection schema
└── styles/
    └── global.css       # Tailwind v4 entry CSS, theme tokens, prose styles
public/                  # Static files served as-is:
                         #   - favicon.svg (source), favicon.png (32x32 fallback)
                         #   - apple-touch-icon.png (180x180)
                         #   - og-image.svg (source), og-image.png (1200x630 social preview)
                         #   - robots.txt (wildcard allow + named AI crawlers)
                         #   - _redirects (Jekyll-era 301s + sitemap.xml redirect)
                         #   - _headers (HSTS, CSP, immutable cache TTL)
                         #   - <uuid>.txt (IndexNow verification key)
                         #   - credit-card-biz-trunk.pdf / .ppt
astro.config.mjs         # Astro configuration (Preact, MDX, sitemap with per-URL lastmod, Tailwind v4)
.github/workflows/       # GitHub Actions (indexnow.yml: pings IndexNow API on push to main)
scripts/                 # One-off generation helpers (e.g. generate-font-fallbacks.mjs)
wrangler.jsonc           # Local Wrangler CLI deploys only — Git-connected Pages doesn't use it
```

## Staging and production

| Branch | Site | How changes get there |
|---|---|---|
| `staging` | https://staging.notafintech.co | Merge a feature branch PR into `staging` |
| `main` | https://www.notafintech.co | Merge a PR from `staging` into `main` |

1. Branch from `staging` and open a PR back into `staging`.
2. After it merges, review the result on the staging site.
3. Open a PR from `staging` into `main` to release: `gh pr create --base main --head staging`.

`staging` is the repo's default branch, so new PRs and Dependabot security PRs target it. `main` only accepts PRs with passing checks. Release with a **merge commit**, not a squash, so the two branches keep a shared history. If something lands on `main` directly (a hotfix), merge `main` back into `staging` afterwards.

Staging differs from production in two ways, both keyed on `CF_PAGES_BRANCH` being anything other than `main`: `BaseLayout.astro` adds a `noindex` meta tag to every page and omits analytics. `public/_headers` also sends `X-Robots-Tag: noindex` on the staging hostname, which covers PDFs and other non-HTML files. Don't block staging in `robots.txt`: crawlers have to fetch a page to see its `noindex`. Staging is publicly reachable, so don't put confidential drafts there.

## Deploying to Cloudflare Pages

### Option A: Connect via Git (recommended)

1. Log in to the [Cloudflare dashboard](https://dash.cloudflare.com) and go to **Workers & Pages**.
2. Click **Create** > **Pages** > **Connect to Git**.
3. Select the **Not-a-Fintech-Company/notafintech-web** repository and the **main** branch.
4. Configure the build settings:
   - **Build command:** `npm run build`
   - **Build output directory:** `dist`
   - **Node.js version:** Read from `.nvmrc`. Use an exact version there, not a codename like `lts/*`, which Cloudflare doesn't support. Don't set a `NODE_VERSION` environment variable, so `.nvmrc` stays the only pin.
5. Click **Save and Deploy**.

Cloudflare will automatically rebuild on every push to the configured branch.

### Option B: Direct upload via Wrangler CLI

1. Install Wrangler globally:
   ```bash
   npm install -g wrangler
   ```

2. Authenticate with Cloudflare:
   ```bash
   wrangler login
   ```

3. Build the site:
   ```bash
   npm run build
   ```

4. Deploy:
   ```bash
   wrangler pages deploy dist
   ```

   On first run, Wrangler will prompt you to create a new project or select an existing one. The project name in `wrangler.jsonc` is `not-a-fintech-company`.

## Custom Domain Setup

1. In the Cloudflare dashboard, go to your Pages project > **Custom domains**.
2. Click **Set up a custom domain** and enter `www.notafintech.co` (primary).
3. Also add `notafintech.co` as a custom domain.
4. Cloudflare will guide you through DNS configuration:
   - If the domain is already on Cloudflare DNS, it will add the required CNAME records automatically.
   - If the domain is on an external registrar, point the DNS to Cloudflare's nameservers or add a CNAME record pointing to `<project-name>.pages.dev`.
5. Set up a Cloudflare redirect rule to redirect `notafintech.co` → `www.notafintech.co` (301).

6. For staging, add `staging.notafintech.co` as a custom domain too, then edit its DNS record so the CNAME target is `staging.notafintech.pages.dev` (proxied). The default target, `notafintech.pages.dev`, would serve production.

The custom domain and redirect rules are configured entirely through the Cloudflare dashboard.

## Environment Variables

No environment variables are required for the build. The site is fully static.

If needed, environment variables can be set in:
- **Cloudflare dashboard:** Pages project > Settings > Environment variables
- **Local development:** Create a `.env` file (not committed to git)

## Analytics

Two analytics services are loaded in `src/layouts/BaseLayout.astro` (inline `<script is:inline async>` tags in the `<head>`):

- **Plausible Analytics** — privacy-friendly, script ID: `pa-W0Dq5s5xrg0nZbo6PsWi5`
- **Google Analytics 4** — measurement ID: `G-VJXL7WCFNM`

To change or remove either, edit the script tags in `BaseLayout.astro`. The CSP in `public/_headers` allowlists both origins; update there too if you swap providers.

## Updating Content

All content lives in `src/content/pages/`. To add or edit pages:

- **Markdown pages** (`.md`): Use standard Markdown with YAML frontmatter (`title`, `description`, `section`, `template`, `publishedAt`, `updatedAt`, `authors`, `draft`, `ogImage`, `hideToc`, `hideSidebar`).
- **MDX pages** (`.mdx`): Use when you need the `GoogleEmbed` component for iframe embeds.
- **Templates**: Pages use one of four templates: `article` (default), `section-index`, `model`, `tool`.

For guides, populate the `authors` field as an array of `{name, url}` objects — these render as a visible byline on the article page and as `Person` objects in the Article JSON-LD.

After editing, open a PR into `staging` (see [Staging and production](#staging-and-production)). Each production release also triggers the IndexNow GitHub Action which submits all sitemap URLs to Bing, Yandex, Naver, and Seznam.

## Troubleshooting

- **Build fails with MDX errors**: Angle-bracket autolinks (`<https://...>`) are not valid in `.mdx` files. Use `[link text](url)` syntax instead.
- **Iframes not loading**: Google Sheets/Docs embeds require `sandbox="allow-scripts allow-same-origin"`. The `GoogleEmbed` component handles this automatically.
- **Search not working**: Pagefind builds the search index during `npm run build` (via the `pagefind --site dist --output-subdir _pagefind` post-build step). It won't work during `npm run dev` — use `npm run preview` to test search locally.
- **Type errors on build**: Run `npm run check` to diagnose TypeScript/Astro type issues before building.
