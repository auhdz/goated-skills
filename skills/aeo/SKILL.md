---
name: aeo
description: Audit and implement Answer Engine Optimization — Schema.org structured data so AI answer engines (Perplexity, ChatGPT, Google AI Overviews) extract structured facts about you or your product.
---

# AEO Superpower

Add structured data so AI answer engines can extract facts about you, your work, and your projects — not just index your pages.

**Run order:** SEO → AEO → GEO. Run `goated-skills:seo` first.

---

## Step 1 — Audit existing structured data

Check what's already there — and critically, check the *prerendered HTML* not the source:

```bash
# Check prerendered output (not src/)
grep "application/ld+json" dist/index.html
grep "@type" dist/index.html

# Check a case study / project page
grep "CreativeWork" dist/work/[project]/index.html

# Check your hiring / contact page
grep "FAQPage" dist/hire-[name]/index.html
```

**If the grep returns nothing** even though you added schema in source: read the critical warning below before continuing.

---

## ⚠️ Critical: Helmet `<script>` tags vs. DOM `<script>` tags

This is the #1 silent failure in AEO for React SPAs with prerendering.

`react-helmet` `<meta>` and `<title>` tags **are** captured by Puppeteer.
`react-helmet` `<script>` tags **are NOT** captured by Puppeteer.

**Wrong — Puppeteer drops this:**
```tsx
<Helmet>
  <script type="application/ld+json">{JSON.stringify(schema)}</script>
</Helmet>
```

**Correct — Puppeteer captures this:**
```tsx
{/* Place directly in JSX return, after </Helmet> */}
<script
  type="application/ld+json"
  dangerouslySetInnerHTML={{ __html: JSON.stringify(schema) }}
/>
```

The `dangerouslySetInnerHTML` script tag is invisible to users. Only crawlers and AI answer engines read it. Zero visual impact.

**Non-SPA frameworks (Next.js, Astro, plain HTML):** This issue doesn't apply — your HTML is generated server-side and schema is always in the output. Just add `<script type="application/ld+json">` normally.

---

## Step 2 — Person or Organization schema on homepage

Add to `index.html` (static, always present) or as a DOM-level script in your homepage component.

```json
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "[Full Name]",
  "url": "https://[domain]",
  "jobTitle": "[Title]",
  "email": "[email]",
  "sameAs": [
    "https://linkedin.com/in/[handle]",
    "https://x.com/[handle]",
    "https://github.com/[handle]"
  ],
  "hasOccupation": {
    "@type": "Occupation",
    "name": "[Job Title]",
    "skills": ["skill1", "skill2", "skill3"]
  },
  "knowsAbout": ["topic1", "topic2", "topic3"],
  "alumniOf": {
    "@type": "CollegeOrUniversity",
    "name": "[University Name]"
  }
}
```

For a company or product, use `@type: "Organization"` instead.

---

## Step 3 — CreativeWork schema on every project page

Each project/case study/portfolio page gets its own schema:

```json
{
  "@context": "https://schema.org",
  "@type": "CreativeWork",
  "name": "[Project Name] — [Your Role]",
  "author": { "@type": "Person", "name": "[Full Name]" },
  "description": "[Outcome-first description with metrics. 1-2 sentences.]",
  "url": "https://[domain]/work/[slug]",
  "keywords": "[role, tools, outcomes, domain]",
  "dateCreated": "[year]"
}
```

**Description must be outcome-first.** Lead with the result, not the problem.

- Good: `+32% task success rate, +40% retention. Led design-to-launch of SnapStudy as Product Design Intern on the Saturn team.`
- Bad: `A case study about designing a feature for Snap.`

**React implementation** (place after `</Helmet>` in each page component):
```tsx
<script
  type="application/ld+json"
  dangerouslySetInnerHTML={{ __html: JSON.stringify({
    "@context": "https://schema.org",
    "@type": "CreativeWork",
    "name": "Project Name — Your Role",
    "author": { "@type": "Person", "name": "Your Name" },
    "description": "+X% metric. Outcome description. Role.",
    "url": "https://[domain]/work/[slug]",
    "keywords": "role, tools, outcomes",
    "dateCreated": "2025"
  }) }}
/>
```

---

## Step 4 — FAQPage schema on high-value pages

Add to your hiring, contact, or services page. These are the questions your target audience (recruiters, clients, investors) actually types into AI assistants.

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What kind of roles is [Name] available for?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "[Specific answer with role types and environments.]"
      }
    },
    {
      "@type": "Question",
      "name": "What companies has [Name] worked at?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "[Chronological list with titles and dates.]"
      }
    },
    {
      "@type": "Question",
      "name": "What is [Name]'s specialty?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "[Specific answer — not generic. Name the actual domains and outcomes.]"
      }
    },
    {
      "@type": "Question",
      "name": "Where is [Name] based?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "[City, State.]"
      }
    },
    {
      "@type": "Question",
      "name": "How can I contact [Name]?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Email [email] or LinkedIn at [url]."
      }
    }
  ]
}
```

---

## Step 5 — Speakable schema on homepage

Marks your hero/bio text for AI voice assistants and answer engines that need a clean spoken summary:

```json
{
  "@context": "https://schema.org",
  "@type": "WebPage",
  "speakable": {
    "@type": "SpeakableSpecification",
    "cssSelector": ["h1", "header p"]
  },
  "url": "https://[domain]"
}
```

Adjust `cssSelector` to match your actual hero text elements.

---

## Step 6 — Verify schemas are in prerendered HTML

Always verify in `dist/`, never just in source:

```bash
# Person schema on homepage
grep '"@type": "Person"' dist/index.html

# CreativeWork on project pages
grep "CreativeWork" dist/work/[project]/index.html
grep "CreativeWork" dist/work/[project2]/index.html

# FAQPage on hiring page
grep "FAQPage" dist/[hire-page]/index.html

# Speakable on homepage
grep "Speakable" dist/index.html
```

If any grep returns nothing: the schema is being lost during prerendering. See the Helmet warning in Step 1 and move the schema to `dangerouslySetInnerHTML`.

---

## Success criteria

- [ ] Homepage contains `Person` or `Organization` schema in prerendered HTML
- [ ] Every project page contains `CreativeWork` schema in prerendered HTML
- [ ] Hiring/contact page contains `FAQPage` schema in prerendered HTML
- [ ] Homepage contains `Speakable` schema
- [ ] All verified in `dist/` output, not just source files

---

## What's next

Run `goated-skills:geo` to add machine-readable LLM content (llms.txt + per-project .md files).
