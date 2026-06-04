---
description: Audit a draft or live page — SEO score, GEO score, and prioritized fixes
argument-hint: <file|URL>
---

# /press:audit

The publish gate. Score content and return a prioritized fix list.

## Input
- `$ARGUMENTS` — a draft path or a live URL.

## Steps
1. **On-page SEO** (`references/seo-checklist.md`): title, meta, headers,
   keyword placement, internal/external links, alt text, URL, readability.
2. **GEO citability** (`references/geo-citability.md`): answer-first structure,
   quotable passages, sourced stats, entities, FAQ, freshness signals.
3. **E-E-A-T signals**: author info, original insight/data, citations, recency.
4. **Technical (URL only)**: indexability, canonical, mobile, page-type match.

## Output
```
PressRank Audit — <title>
────────────────────────────
SEO score:   78/100
GEO score:   69/100
Verdict:     NEEDS WORK  (publish bar: SEO ≥ 80, GEO ≥ 70)

Fix first (high impact):
1. Title is 71 chars → trim to ≤ 60
2. No FAQ block → add 3–5 Q&A for AI citation
3. Primary keyword missing from first 100 words

Nice to have:
- Add one original data point for E-E-A-T
- Cross-link to 2 related posts
```

If both scores clear the bar, recommend `/press:publish`. Otherwise list the
exact edits and offer to apply them.
