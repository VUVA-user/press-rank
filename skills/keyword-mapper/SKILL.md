---
name: keyword-mapper
description: Map primary, secondary, and semantic keywords across an article outline with intent tags and placement rules. Use when planning keyword coverage or checking for stuffing/cannibalization.
version: "1.0.0"
license: MIT
when_to_use: "Use when the user wants to plan keyword placement, map keywords to sections, check keyword density, or avoid cannibalization across an outline or draft."
metadata:
  tags: [seo, keyword-research, keyword-mapping, content-planning]
  triggers:
    - "map keywords"
    - "keyword placement"
    - "where should keywords go"
    - "check keyword density"
    - "avoid cannibalization"
    - "キーワードマッピング"
---

# Keyword Mapper

Turns a keyword set into a placement plan across an outline so coverage is
complete without stuffing.

## Quick start
```
Map these keywords across my outline: <keywords> / <outline>
```

## Instructions

1. **Classify intent** for each keyword: informational, commercial,
   transactional, or navigational.

2. **Assign roles:**
   - **Primary** — one per article. Owns the H1 and the page's core promise.
   - **Secondary** — 3–6 closely related terms, each owning a section.
   - **Semantic / LSI** — supporting terms woven into body copy for topical depth.

3. **Placement rules** for the primary keyword: H1, first 100 words, at least one
   H2, image alt text, and the conclusion. Keep total density ≤ 2%.

4. **Cannibalization guard.** If two URLs/sections target the same primary
   keyword, flag it and recommend consolidating or re-targeting one.

5. **Output a map:**
   ```
   | Section (H2/H3) | Keyword | Role | Intent |
   |-----------------|---------|------|--------|
   ```

## Next best skill
`wp-article-writer` to draft against the map, or `internal-linker` for anchors.
