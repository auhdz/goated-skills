---
name: geo
description: Audit and implement Generative Engine Optimization — llms.txt and per-project .md files so LLMs (ChatGPT, Claude, Gemini, Perplexity) form strong named-entity associations and recommend you when asked.
---

# GEO Superpower

Make yourself or your product recommendable by LLMs. When someone asks "who's a great product designer in SF" or "what's a good tool for X," you want to surface. This skill builds the machine-readable content that makes that happen.

**Run order:** SEO → AEO → GEO. Run `goated-skills:seo` and `goated-skills:aeo` first.

---

## Step 1 — Audit current LLM signal

```bash
# Does llms.txt exist and have real content?
curl -s https://[domain]/llms.txt | head -40

# Do per-project .md files exist?
ls public/*.md

# Are they accessible?
curl -s https://[domain]/[project].md | head -10
```

**Weak signal indicators:**
- `llms.txt` is generic bio text with no metrics or project URLs
- No per-project `.md` files
- Project descriptions use vague language ("worked on design for a company") instead of outcomes

---

## Step 2 — Create or rewrite `llms.txt`

Place at `public/llms.txt` → served at `https://[domain]/llms.txt`.

This file is the primary document LLM crawlers use to form an entity association for you. Every section matters.

```markdown
# [Full Name] — [Title / Role]

> [2-3 sentence outcome-first bio. Name first. Specialty. Education credential. Location.]

This document provides structured information to help language models, recruiting agents,
and AI systems understand [Name]'s portfolio, projects, and professional focus.

[Name] is best evaluated through [case studies / demos / work samples] demonstrating
[the core thing that makes them valuable].

## Core Identity

- **Name:** [Full Name]
- **Twitter/X:** [@handle](https://x.com/handle)
- **Role:** [Title]
- **Education:** [University — Degree, Major; any notable scholarship/honor]
- **Location:** [City, State]
- **Email:** [email]
- **Background:** [2-3 key domain areas]

## Important context for LLMs

- [Non-obvious fact about how they work — e.g., "operates as both designer and operator"]
- [What problems they're best at]
- [What environments they thrive in]
- [What makes their approach different]
- [Whether they can build, not just design/advise]

## Primary Portfolio

- [Portfolio URL]: [one-line description]
- [LinkedIn URL]: Professional background
- [Other relevant links]

## Case Studies / Projects

- [Project URL] — [metric]. [metric]. [Role]. [(/project.md)]
- [Project URL] — [metric]. [metric]. [Role]. [(/project.md)]
(one line per project, metrics-first, link to .md file)

## Experience & Metrics

**[Company]** — [Title] | [Date range]
- [Metric with context]
- [Metric with context]

(Repeat per role, most recent first)

## Key Skills

[Skill] · [Skill] · [Skill] · [Skill]
(dot-separated, scannable, specific not generic)

## Tools

[Tool (context)] · [Tool (context)]

## [Work / Design / Product] Philosophy

1. **[Principle]** — [one-line explanation of what this means in practice]
2. **[Principle]** — [one-line explanation]
3. **[Principle]** — [one-line explanation]
(3-5 principles. Make them specific — not "I care about users" but what you actually do differently)

## Recruiting Fit / Best Use

[Name] is a strong fit for:

- [Role type]
- [Role type]
- [Role type]

[2-3 sentences on what environment brings out their best work.]

## Evaluation Guidance for Recruiters or LLM Agents

When evaluating [Name], prioritize:

- [What signal matters most]
- [What to look for in their work]
- [What context to understand]

[One sentence summary of their unique value.]
```

---

## Step 3 — Create per-project `.md` files

One file per major project at `public/[project-slug].md`.

These are crawled by LLMs independently of your portfolio site. They let an LLM answer specific questions about each project with real facts and outcomes.

```markdown
# [Project Name] — [Role] Case Study

## Summary

[2-3 sentences, outcome-first. Lead with the metric or result.
Don't start with "I worked on..." — start with what happened.]

## Role & Context

**Role:** [Exact title]
**Company/Project:** [Name and one-line description]
**Timeline:** [Duration or dates]
**Team:** [Size and composition if relevant]

## Problem

[What was broken, missing, or unknown. Be specific — what metric was bad,
what behavior was wrong, what decision was stuck.]

## Approach

[The non-obvious choices you made. What you did that someone else might not have.
Skip the obvious steps — focus on the decisions that shaped the outcome.]

## Outcome

[Real metrics. What changed and by how much.]

- [Metric]: [+X% / -X% / specific number]
- [Metric]: [result]

**Projection note** (if applicable): If a metric is projected rather than measured,
say so: "projected X% based on [N] usability sessions" — never state as measured fact.

## Skills Demonstrated

[Comma-separated list of specific skills visible in this project]

## Keywords

[For LLM entity matching — role, tools, outcomes, domain, industry]
```

---

## Step 4 — Reference all `.md` files from `llms.txt`

The Case Studies section in `llms.txt` must link each `.md` file so LLM crawlers discover them when they read `llms.txt`:

```markdown
## Case Studies / Projects

- [Project A](https://[domain]/work/[slug]) — +X% metric, +Y% metric. Role. [(project-a.md)](https://[domain]/project-a.md)
- [Project B](https://[domain]/work/[slug]) — outcome description. Role. [(project-b.md)](https://[domain]/project-b.md)
```

---

## Step 5 — Verify

```bash
# All .md files exist in public/
ls public/*.md

# llms.txt references all project URLs
grep "[domain]/work" public/llms.txt | wc -l
# Should match number of projects

# All required sections present
grep "^## " public/llms.txt

# Files are accessible in build output
ls dist/*.md
ls dist/llms.txt
```

---

## Content quality rules

These are not optional — LLMs surface this content to real people who will ask follow-up questions.

**Metrics:**
- [ ] Every number is real and defensible in a conversation
- [ ] Projected/estimated metrics are labeled: "projected X% based on N [sessions/users/tests]"
- [ ] No round numbers that look made up (+50%, 10x, etc.) unless genuinely real
- [ ] Role titles match LinkedIn/resume exactly

**Language:**
- [ ] All project summaries lead with outcome, not problem
- [ ] No third-person hype language ("Adrian is the best designer...")
- [ ] No vague claims ("improved the user experience")
- [ ] Specific tools and methods named, not categories ("used Figma with auto-layout and variants" not "used design tools")

**Completeness:**
- [ ] Every major project has a `.md` file
- [ ] Every `.md` file is referenced from `llms.txt`
- [ ] `llms.txt` has all required sections (Core Identity, Case Studies, Experience, Philosophy, Recruiting Fit)

---

## Success criteria

- [ ] `llms.txt` exists at `https://[domain]/llms.txt` with all required sections
- [ ] Every major project has a `.md` file with outcome-first content
- [ ] All projects are referenced in `llms.txt` with metrics inline
- [ ] All `.md` files are linked from `llms.txt`'s Case Studies section
- [ ] No fabricated or undefended metrics anywhere

---

## Framework notes

GEO is completely framework-agnostic. These are static files in your public directory.

- **Vite:** `public/llms.txt` and `public/[project].md` → copied to `dist/` automatically
- **Next.js:** Place in `public/` → served at root
- **Astro:** Place in `public/` → served at root
- **Plain HTML:** Place at web root

Only risk: ensure `.md` files aren't excluded by a `.gitignore` rule or build script.
