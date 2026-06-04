---
name: wp-article-writer
description: Write WordPress-ready SEO + GEO articles with search-intent structure, snippet targeting, and front matter that maps to the REST API. Use when drafting a blog post or article for WordPress.
version: "1.0.0"
license: MIT
when_to_use: "Use when the user wants to write, draft, or create a WordPress article, blog post, or guide — especially targeting a keyword. Also when they paste a brief and ask for a draft."
metadata:
  tags: [seo, geo, wordpress, content-writing, blog, article]
  triggers:
    - "write a wordpress article"
    - "write a blog post"
    - "draft an article about"
    - "create an SEO article"
    - "write a post targeting"
    - "ブログ記事を書いて"
    - "WordPress記事を作成"
---

# WP Article Writer

Drafts a complete, WordPress-ready article optimized for search ranking and AI
citation in a single pass.

## Quick start
```
Write a WordPress article about "<topic>" targeting "<keyword>"
```

## What it produces
A Markdown draft with front matter (the contract in `CLAUDE.md`) plus a body
structured for intent and citability.

## Instructions

1. **Match search intent.** Decide the format from the query — guide, how-to,
   listicle, or comparison — and structure accordingly. Open with an
   answer-first introduction that resolves the query in 2–3 sentences.

2. **Header architecture.** H2/H3 headers mirror real search questions. One H1
   (the title). Every section earns its place against intent.

3. **Keyword placement** (hand off detail to `keyword-mapper`):
   - Primary keyword: H1, first 100 words, ≥1 H2, conclusion.
   - Secondary + semantic terms distributed naturally. Density ≤ 2%.

4. **GEO layer** (hand off to `geo-optimizer`):
   - Self-contained, quotable paragraphs an AI can lift verbatim.
   - Sourced statistics (`According to <source>, ...`).
   - An FAQ block of 3–5 real questions.
   - Named entities (products, people, organizations, standards).

5. **Snippet targets.** Include at least one definition box, ordered list, or
   comparison table positioned to win a featured snippet.

6. **Front matter.** Emit `title`, `slug`, `meta_title`, `meta_description`,
   `primary_keyword`, `secondary_keywords`, `categories`, `tags`,
   `status: draft`, and `schema`.

## Quality bar
- Intent matched; no keyword stuffing.
- Active voice, short paragraphs, scannable lists.
- Every number names its source. Never fabricate stats or quotes.

## Next best skill
`meta-yoast` for metadata, then `schema-builder`, then run `/press:audit`.
