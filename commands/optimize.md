---
description: Run a final on-page SEO + GEO polish pass with a scored report
argument-hint: <file>
---

# /press:optimize

Polish an existing draft and report what changed and why.

## Input
- `$ARGUMENTS` — path to a draft (e.g. `drafts/<slug>.md`).

## Steps
1. **On-page pass** (see `references/seo-checklist.md`):
   - Title ≤ 60 chars, meta description ≤ 155 chars, one H1.
   - Logical H2/H3 hierarchy, descriptive anchor text.
   - Primary keyword placement (H1, intro, ≥1 H2, conclusion).
   - Image alt text present and descriptive.
   - Internal-link suggestions (delegate to `internal-linker`).
2. **GEO pass** (see `references/geo-citability.md`):
   - Answer-first paragraphs; one idea per paragraph.
   - Quotable, self-contained sentences with sources.
   - FAQ block and entity coverage.
3. **Readability** — short sentences, active voice, scannable lists.
4. **Score** — compute SEO (0-100) and GEO citability (0-100).

## Output
Edit the draft in place, then print a short report:

```
SEO score:  82/100  (was 64)
GEO score:  71/100  (was 48)
Changes:
- Tightened title to 57 chars
- Added FAQ block (4 Q&A)
- Added 3 internal-link suggestions
Remaining (optional):
- Add an original data point or screenshot for E-E-A-T
```

Recommend `/press:meta` and `/press:schema` next, then `/press:audit` as the gate.
