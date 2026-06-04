---
name: schema-builder
description: Build valid JSON-LD structured data (Article, BlogPosting, FAQPage, HowTo, BreadcrumbList) from article content for rich results and AI parsing. Use when adding schema markup to a WordPress post.
version: "1.0.0"
license: MIT
when_to_use: "Use when the user wants schema markup, structured data, JSON-LD, rich results, FAQ schema, or HowTo schema for an article or page."
metadata:
  tags: [seo, schema, structured-data, json-ld, rich-results]
  triggers:
    - "add schema markup"
    - "structured data"
    - "json-ld"
    - "FAQ schema"
    - "HowTo schema"
    - "rich results"
    - "構造化データ"
---

# Schema Builder

Generates valid JSON-LD that maps to the content and improves rich results plus
AI parsing. Templates in `templates/schema/`.

## Quick start
```
Generate schema markup for <draft or URL>
```

## Instructions

1. **Detect types** from the content:
   - Always: `Article` (or `BlogPosting`) + `BreadcrumbList`.
   - FAQ block present → `FAQPage`.
   - Step-by-step instructions → `HowTo`.

2. **Populate from front matter + body**: `headline`, `author`, `datePublished`,
   `dateModified`, `image`, `publisher`, `mainEntityOfPage`.

3. **Placeholders, not fabrication.** Use `https://example.com/...` and
   `<Author Name>` for unknown values. Never invent author identities, review
   counts, or ratings.

4. **Validate** structure against the templates and against schema.org required
   fields. Output a single `<script type="application/ld+json">` block.

5. **List required fill-ins** the user must complete before going live.

> Do **not** emit `Review` / `AggregateRating` unless real, verifiable ratings
> exist — fabricated ratings violate Google's structured-data policies.

## Next best skill
`/press:publish` (schema injected into the post), or `/press:audit`.
