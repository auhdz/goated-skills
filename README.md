# goated-skills

Three Claude Code skills for making any web project maximally discoverable — by Google, AI answer engines, and LLMs.

## Skills

| Skill | What it does |
|-------|-------------|
| `goated-skills:seo` | Prerendering, sitemap, per-page meta tags — real HTML for crawlers |
| `goated-skills:aeo` | Schema.org structured data — Person, CreativeWork, FAQPage, Speakable |
| `goated-skills:geo` | llms.txt + per-project .md files — LLM entity association |

Run them in order: SEO → AEO → GEO. Each works standalone but they compound.

## Install

```bash
claude plugins add github.com/auhdz/goated-skills
```

## Usage

In any Claude Code session:

```
/seo    → runs goated-skills:seo
/aeo    → runs goated-skills:aeo
/geo    → runs goated-skills:geo
```

Or invoke via the Skill tool: `goated-skills:seo`, `goated-skills:aeo`, `goated-skills:geo`

## Framework support

- **Vite + React** — full support, all known gotchas documented (createRequire shim, chrome78 target, maxConcurrentRoutes, renderAfterTime)
- **Next.js** — supported, prerendering step skipped (already SSR/SSG)
- **Astro** — supported, prerendering step skipped
- **Plain HTML** — supported
