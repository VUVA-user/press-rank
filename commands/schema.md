---
description: Generate valid JSON-LD structured data (Article, FAQ, HowTo, Breadcrumb)
argument-hint: <file|URL>
---

# /press:schema

Generate JSON-LD structured data that maps to the content and improves both rich
results and AI parsing.

## Input
- `$ARGUMENTS` — a draft path or URL.

## Steps
1. Detect applicable schema types from the content:
   - Always: `Article` (or `BlogPosting`) + `BreadcrumbList`.
   - If a FAQ block exists: `FAQPage`.
   - If step-by-step instructions exist: `HowTo`.
2. Populate from front matter and body — headline, author, datePublished,
   image, publisher, and `mainEntityOfPage`.
3. Use placeholders (`https://example.com/...`, `<Author Name>`) for anything
   not present; never invent author identities or fake review counts.
4. Validate structure against the templates in `templates/schema/`.

## Output
A single `<script type="application/ld+json">` block ready to paste into the
WordPress post (or inject via the publisher). Note any field the user must fill
in before going live.

> Do not generate `Review` / `AggregateRating` schema unless real, verifiable
> ratings exist — fabricated ratings violate Google's guidelines.
