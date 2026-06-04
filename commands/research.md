---
description: Build a keyword + SERP intent + competitor-gap research brief for a topic
argument-hint: <topic>
---

# /press:research

Produce a research brief that a writer can hand straight to `/press:write`.

## Input
- `$ARGUMENTS` — the topic or seed keyword.

## Steps
1. **Seed expansion.** Derive 15–30 keyword variations grouped by intent
   (informational, commercial, transactional, navigational). If DataForSEO is
   configured in `.env`, pull volume + difficulty; otherwise estimate and label
   estimates clearly.
2. **SERP intent read.** For the primary keyword, characterize what currently
   ranks: page type (guide, listicle, product, tool), dominant angle, average
   word count, and whether an AI Overview / featured snippet is present.
3. **Competitor gap.** List 3–5 top results and what they each cover. Flag
   subtopics they *all miss* (the gap to win) and entities they *all mention*
   (table stakes you must include).
4. **GEO angle.** Identify 2–3 questions an AI assistant would answer from this
   page and the quotable facts it would cite.
5. **Recommended outline.** H2/H3 skeleton with the target keyword mapped to
   each section and the search intent it serves.

## Output
Save to `research/<slug>.md` with this shape:

```markdown
# Research Brief: <topic>
- Primary keyword: <kw> (vol / difficulty / intent)
- Secondary keywords: [...]
- Search intent: <type>
- Recommended format: <guide | listicle | how-to | comparison>
- Target word count: <range>
## SERP snapshot
## Competitor gaps (win these)
## Table stakes (must include)
## GEO questions to answer
## Recommended outline (H2/H3 + keyword map)
```

Then suggest: `Run /press:write <topic> to draft from this brief.`
