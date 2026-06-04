---
name: meta-yoast
description: Generate Yoast / Rank Math-compatible SEO title, meta description, slug, and Open Graph tags within character limits. Use when writing meta tags or social preview metadata for WordPress.
version: "1.0.0"
license: MIT
when_to_use: "Use when the user wants a meta title, meta description, SEO slug, or Open Graph / Twitter card tags — especially for a WordPress post using Yoast or Rank Math."
metadata:
  tags: [seo, meta-tags, yoast, rank-math, open-graph, serp]
  triggers:
    - "write a meta description"
    - "SEO title"
    - "yoast meta"
    - "rank math title"
    - "open graph tags"
    - "メタディスクリプション"
---

# Meta (Yoast / Rank Math)

Generates SERP and social metadata that fits WordPress SEO plugins.

## Quick start
```
Write the meta title and description for <draft or URL>
```

## Instructions

1. **SEO title** — 3 options, each ≤ 60 characters. Primary keyword near the
   front. Compelling but not clickbait. Front-load the value.

2. **Meta description** — 2 options, each ≤ 155 characters. Include the keyword,
   a clear benefit, and a soft CTA. Write for click-through, not stuffing.

3. **Slug** — lowercase, hyphenated, 3–6 meaningful words, no stop-word filler
   and no dates unless evergreen relevance demands it.

4. **Open Graph + Twitter** — `og:title`, `og:description`, `og:type: article`,
   `og:image` (placeholder if none), `twitter:card: summary_large_image`.

5. **Field mapping** — note which Yoast / Rank Math fields each value maps to so
   it can be set programmatically on publish.

## Output
A YAML block ready for the front matter or the publisher. Flag if the title or
description exceeds limits.

## Next best skill
`schema-builder`, then `/press:publish`.
