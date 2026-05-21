---
name: seo
description: Audit and implement Search Engine Optimization for any web project — prerendering, sitemap, per-page meta tags. Run before aeo and geo.
---

# SEO Superpower

Make any web project fully crawlable by Google and Bing. Covers prerendering for SPAs, sitemap generation, and per-page meta tags.

**Run order:** SEO → AEO → GEO. This skill first.

---

## Step 1 — Pre-flight audit

Answer these before touching anything:

```bash
# Is it an SPA? (blank shell = needs prerendering)
curl -s https://[domain] | grep -c "<div id="root">"

# Does sitemap.xml exist?
curl -s https://[domain]/sitemap.xml | head -5

# Does robots.txt have a Sitemap directive?
curl -s https://[domain]/robots.txt

# What does the current <title> look like?
curl -s https://[domain] | grep "<title>"
```

**SPA signals:** React, Vue, Svelte without SSR → crawlers get a blank `<div id="root">`. Fix with prerendering.
**Non-SPA:** Next.js (App/Pages Router), Astro, plain HTML → skip Step 2, go straight to Step 3.

---

## Step 2 — Fix prerendering (SPA only)

Install static HTML generation so crawlers see real content without running JavaScript.

### Vite + React

```bash
npm install --save-dev vite-plugin-prerender @prerenderer/renderer-puppeteer
```

`vite.config.ts` — full working config with all known gotchas pre-fixed:

```ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import path from "path";
import { createRequire } from "module";

// vite-plugin-prerender 1.0.8 ships a mixed ESM/CJS module that calls require() internally.
// createRequire shim lets us load it without a runtime crash.
const require = createRequire(import.meta.url);

export default defineConfig(({ mode }) => ({
  // build.target: "chrome78" — bundled Chromium 78 (2019) doesn't support optional chaining.
  // Forces esbuild to transpile ?. away so Puppeteer can parse the bundle.
  build: { target: "chrome78" },
  plugins: [
    react(),
    mode === "production" && (() => {
      const prerender = require("vite-plugin-prerender");
      const PuppeteerRenderer = require("@prerenderer/renderer-puppeteer");
      return prerender({
        staticDir: path.join(__dirname, "dist"),
        // server.host: without this, Puppeteer connects to http://undefined:8000/ and crashes.
        server: { host: "localhost" },
        routes: [
          "/",
          // Add all your routes here
        ],
        renderer: new PuppeteerRenderer({
          // 8000ms: some pages mount slower than 5s default — titles weren't captured.
          renderAfterTime: 8000,
          // maxConcurrentRoutes: 1 — react-helmet uses a global singleton.
          // Concurrent renders corrupt each other's title state. Render one at a time.
          maxConcurrentRoutes: 1,
        }),
      });
    })(),
  ].filter(Boolean),
}));
```

### Next.js

Already SSR/SSG by default. Skip this step. Use `generateMetadata()` per page for meta tags (Step 4).

### Astro

Already static by default. Skip this step. Use frontmatter `title` and `description` in each `.astro` file.

---

## Step 3 — Sitemap + robots.txt

**`public/sitemap.xml`:**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://[domain]/</loc>
    <lastmod>[YYYY-MM-DD]</lastmod>
    <priority>1.0</priority>
  </url>
  <!-- Add one <url> block per route -->
  <!-- priority: 1.0 homepage, 0.9 key pages, 0.8 content pages, 0.7 utility -->
</urlset>
```

**`public/robots.txt`** — add this line:

```
Sitemap: https://[domain]/sitemap.xml
```

**`index.html` `<head>`** — add:

```html
<link rel="sitemap" type="application/xml" href="/sitemap.xml">
```

---

## Step 4 — Per-page meta tags

Every page needs a unique `<title>` and `<meta description>`. Generic shared titles hurt SEO.

**Title format:** `[Outcome or Project Name] — [Person/Brand Name] | [Location or Specialty]`

- Good: `Snap Inc. Case Study — Product Design Intern | Adrian Hernandez`
- Bad: `My Portfolio`
- Bad: same title on every page

**Meta description:** 150–160 chars. Problem + outcome + role. No keyword stuffing.

**OG tags per page:**
```html
<meta property="og:url" content="https://[domain]/[page-path]" />
<meta property="og:title" content="[same as <title>]" />
<meta property="og:description" content="[same as meta description]" />
```

**Check `twitter:site`** — if it's set to a third-party tool (Lovable, Webflow, Framer, etc.), fix it:
```html
<meta name="twitter:site" content="@[your-handle]" />
```

### React + react-helmet

```tsx
import { Helmet } from "react-helmet";

// In your page component:
<Helmet>
  <title>Project Name — Your Name | Specialty</title>
  <meta name="description" content="150-160 char outcome-first description." />
  <meta property="og:url" content="https://[domain]/[page]" />
  <meta property="og:title" content="Project Name — Your Name | Specialty" />
  <meta property="og:description" content="Same as meta description." />
</Helmet>
```

### Next.js (App Router)

```ts
// app/work/[slug]/page.tsx
export async function generateMetadata({ params }) {
  return {
    title: "Project Name — Your Name | Specialty",
    description: "150-160 char outcome-first description.",
    openGraph: {
      url: `https://[domain]/work/${params.slug}`,
      title: "Project Name — Your Name | Specialty",
      description: "Same as meta description.",
    },
  };
}
```

---

## Step 5 — Verify

```bash
# Build (Vite example)
npm run build

# All routes generated HTML
find dist -name "index.html" | sort

# Unique titles on key pages
grep "<title>" dist/index.html
grep "<title>" dist/work/[project]/index.html

# Sitemap in output
ls dist/sitemap.xml
grep -c "<loc>" dist/sitemap.xml

# twitter:site is yours, not a third-party tool
grep "twitter:site" dist/index.html
```

---

## Success criteria

- [ ] All routes return real HTML (content visible without JavaScript)
- [ ] `sitemap.xml` in dist lists all routes
- [ ] Every page has a unique, outcome-first `<title>` containing the person/brand name
- [ ] `twitter:site` is correct (not a third-party tool's handle)
- [ ] `robots.txt` has `Sitemap:` directive pointing to your domain

---

## What's next

Run `goated-skills:aeo` to add structured data for AI answer engines.
