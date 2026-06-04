---
name: content-refresher
description: Refresh declining or outdated WordPress posts with current stats, GEO updates, new sections, and a re-publish strategy. Use when traffic drops or content is stale.
version: "1.0.0"
license: MIT
when_to_use: "Use when the user wants to update, refresh, or revive an existing post — declining traffic, outdated stats, old year in title, or to re-optimize for AI search."
metadata:
  tags: [seo, geo, content-refresh, content-update, republishing]
  triggers:
    - "refresh this post"
    - "update old content"
    - "traffic is dropping"
    - "revive this article"
    - "re-optimize for AI"
    - "記事をリライト"
---

# Content Refresher

Updates an existing post to recover rankings and add AI citability, then plans
the re-publish.

## Quick start
```
Refresh this post — it's losing traffic: <draft or URL>
```

## Instructions

1. **Diagnose.** If GA4 / Search Console are configured, identify what queries
   the page lost. Otherwise audit the content directly with `/press:audit`.

2. **Update facts.** Replace outdated stats, years, prices, and screenshots with
   current sourced data. Update the title year if it's a "best of <year>" post.

3. **Fill gaps.** Add sections for subtopics now ranking that the post misses
   (search-intent drift). Remove or merge thin sections.

4. **GEO upgrade.** Apply `geo-optimizer` — answer-first leads, FAQ block, fresh
   entities, and a visible "Updated <date>".

5. **Re-publish strategy.** Update `dateModified`, keep the URL/slug stable,
   refresh internal links, and resubmit to Search Console / sitemap.

## Output
The edited draft, a changelog of what changed and why, and before/after SEO + GEO
scores.

## Next best skill
`/press:audit` to confirm the lift, then `/press:publish` to update live.
