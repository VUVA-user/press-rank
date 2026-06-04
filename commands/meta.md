---
description: Generate Yoast/Rank Math title, meta description, slug, and OG tags
argument-hint: <file|URL>
---

# /press:meta

Produce search-engine and social metadata for a draft or page.

## Input
- `$ARGUMENTS` — a draft path or a URL to read.

## Steps
1. Identify the primary keyword and the page's core promise.
2. Generate **3 title options** (≤ 60 chars each), keyword near the front,
   click-worthy without clickbait.
3. Generate **2 meta descriptions** (≤ 155 chars), include the keyword and a
   clear value proposition + soft CTA.
4. Propose a clean **slug** (lowercase, hyphenated, no stop-word filler).
5. Generate **Open Graph + Twitter** tags (`og:title`, `og:description`,
   `og:type`, `twitter:card`).

## Output
```yaml
slug: best-ergonomic-office-chairs
titles:
  - "8 Best Ergonomic Office Chairs (2026, Tested)"   # 47 chars
  - "..."
meta_descriptions:
  - "..."                                              # 148 chars
og:
  og:title: "..."
  og:description: "..."
  og:type: article
  twitter:card: summary_large_image
```

These map directly to Yoast / Rank Math fields on publish. Recommend
`/press:schema` next.
