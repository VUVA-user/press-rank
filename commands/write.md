---
description: Draft a full SEO + GEO optimized WordPress article from a topic or brief
argument-hint: <topic>
---

# /press:write

Write a complete, WordPress-ready draft optimized for both search ranking and
AI citation.

## Input
- `$ARGUMENTS` — the topic. If a brief exists at `research/<slug>.md`, read and
  follow it. Otherwise generate a lightweight brief first.

## Steps
1. **Load context.** Read the research brief and any files under `context/`
   (brand voice, target keywords, style guide) if present.
2. **Structure for intent.** Open with an answer-first introduction that
   resolves the query in the first 2–3 sentences (snippet + AI citation bait).
   Use H2/H3 headers that mirror real search questions.
3. **Integrate keywords naturally.** Primary keyword in the H1, first 100 words,
   one H2, and the conclusion. Secondary + semantic keywords distributed without
   stuffing. (Delegate to the `keyword-mapper` skill.)
4. **GEO pass.** Add quotable stats with sources, a short FAQ block, named
   entities, and self-contained paragraphs an AI can lift verbatim. (Delegate to
   `geo-optimizer`.)
5. **WordPress front matter.** Emit the frontmatter contract (see `CLAUDE.md`)
   with title, slug, meta_title, meta_description, keywords, categories, tags,
   and `status: draft`.

## Output
Save to `drafts/<slug>.md`. End by recommending:
`Run /press:optimize drafts/<slug>.md, then /press:audit before publishing.`

## Quality bar
- Search intent matched, no keyword stuffing (density ≤ 2%).
- At least one snippet-target block (definition, list, or table).
- FAQ block with 3–5 real questions.
- Every claim that cites a number names its source.
