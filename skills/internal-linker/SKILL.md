---
name: internal-linker
description: Suggest contextual internal links with descriptive anchor text, fix orphan pages, and distribute link authority across a WordPress site. Use for internal linking and site architecture.
version: "1.0.0"
license: MIT
when_to_use: "Use when the user wants internal link suggestions, anchor-text help, orphan-page fixes, or to improve internal link structure / authority flow on a site."
metadata:
  tags: [seo, internal-linking, site-architecture, anchor-text]
  triggers:
    - "internal links"
    - "suggest internal links"
    - "anchor text"
    - "orphan pages"
    - "link structure"
    - "内部リンク"
---

# Internal Linker

Plans contextual internal links so authority flows to priority pages and no post
is orphaned.

## Quick start
```
Suggest internal links for <draft>, given my existing posts: <list/sitemap>
```

## Instructions

1. **Inventory targets.** Use the user's sitemap, post list, or prior cluster
   plan. If none, ask for the URLs/titles available to link to.

2. **Contextual links.** For the current draft, suggest 3–8 internal links where
   the surrounding text is genuinely relevant — never forced.

3. **Anchor text.** Use descriptive, varied anchors that include the target
   page's keyword. Avoid generic "click here" and avoid exact-match over-use.

4. **Authority flow.** Link from high-authority pages to priority targets; link
   pillar ↔ spokes per the cluster map.

5. **Orphan fix.** Flag any provided page with zero inbound internal links and
   propose where to add one.

## Output
```
| Anchor text | From (context) | → Target page |
|-------------|----------------|---------------|
```
Plus an orphan-page list with proposed fixes.

## Next best skill
`/press:audit` to confirm link coverage, or `/press:cluster` for structure.
