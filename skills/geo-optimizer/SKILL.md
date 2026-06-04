---
name: geo-optimizer
description: Make content quotable and citable by AI answer engines (ChatGPT, Perplexity, Google AI Overviews) with answer-first structure, sourced stats, entities, and FAQ blocks. Use for GEO / AI-search optimization.
version: "1.0.0"
license: MIT
when_to_use: "Use when the user wants content cited by AI assistants, mentions GEO, AI Overviews, ChatGPT search, Perplexity, AI citability, or 'get quoted by AI'."
metadata:
  tags: [geo, ai-search, citability, llm-optimization, aeo]
  triggers:
    - "optimize for AI search"
    - "get cited by ChatGPT"
    - "GEO optimization"
    - "AI Overviews"
    - "make this quotable"
    - "AIに引用されやすく"
---

# GEO Optimizer

Generative Engine Optimization: structure content so AI answer engines quote and
cite it. Scored against `references/geo-citability.md`.

## Quick start
```
Optimize this article so AI assistants cite it: <draft>
```

## Instructions

1. **Answer-first.** Each section's first sentence directly answers its header
   question. AI engines lift the lead sentence — make it self-contained.

2. **Quotable units.** Write standalone sentences that make sense out of context
   (no "as mentioned above"). One idea per paragraph.

3. **Sourced facts.** Pair every statistic with an attribution
   (`According to <org> (<year>), ...`). AI engines prefer citable claims.
   Never invent sources or numbers.

4. **Entities.** Name concrete products, organizations, people, standards, and
   places. Entity density helps AI map your page to a topic.

5. **FAQ block.** Add 3–5 real questions with concise, complete answers — prime
   material for AI extraction and `FAQPage` schema.

6. **Structure signals.** Definition boxes, comparison tables, and ordered steps
   are easy for AI to parse and reuse.

7. **Freshness.** Surface a visible "last updated" date and current-year stats
   where relevant.

## Output
Edited content plus a short GEO note: what was added and the citability score.

## Next best skill
`schema-builder` (FAQPage / HowTo), then `/press:audit`.
