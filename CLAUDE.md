# PressRank — Claude Code Context

PressRank is a Claude Code plugin for **WordPress SEO + GEO article creation**. It provides 7 auto-activating skills and 8 `/press:` commands that move a topic from research to a published, schema-marked WordPress post.

## Skills (auto-activate from intent)

| Skill | Role |
|-------|------|
| `wp-article-writer` | Draft WordPress-ready articles with search-intent structure |
| `keyword-mapper` | Map primary / secondary / semantic keywords across the outline |
| `geo-optimizer` | Make passages quotable and citable by AI answer engines |
| `meta-yoast` | Yoast / Rank Math-compatible title + meta description |
| `schema-builder` | Valid JSON-LD (Article, FAQ, HowTo, Breadcrumb) |
| `internal-linker` | Contextual internal links, orphan-page fixes |
| `content-refresher` | Refresh declining posts and re-publish |

## Commands (`/press:`)

```
/press:research <topic>   — keyword + SERP + competitor-gap brief → research/
/press:write <topic>      — full SEO + GEO draft → drafts/
/press:optimize <file>    — on-page + GEO polish with scored report
/press:meta <file|URL>    — title tag, meta description, slug, OG tags
/press:schema <file|URL>  — JSON-LD structured data
/press:cluster <topic>    — pillar + supporting cluster with link map
/press:audit <file|URL>   — SEO score, GEO score, prioritized fixes
/press:publish <file>     — push to WordPress via REST API
```

## Operating principles

- **WordPress-first output.** Every draft maps to REST API fields: `title`, `slug`, `excerpt`, `content`, `categories`, `tags`, plus Yoast/Rank Math meta. Front matter at the top of each draft carries these fields.
- **SEO + GEO together.** Structure for ranking (intent match, headers, internal links) and for AI citation (answer-first paragraphs, named entities, quotable stats, FAQ blocks).
- **Graceful degradation.** All skills work with user-provided inputs. Live data (DataForSEO, GSC, GA4, WordPress) is optional and read from a local `.env`.
- **Scoring.** `/press:audit` returns an SEO score (0-100) and a GEO citability score (0-100). Aim for SEO ≥ 80 and GEO ≥ 70 before publishing.

## Security rules (public repo)

- **Never** read, print, or commit `.env`, credentials, app passwords, or API tokens.
- `.env` and `credentials/` are git-ignored. Only `templates/.env.example` (placeholders) is tracked.
- Generated working folders (`research/`, `drafts/`, `rewrites/`) are git-ignored — they may contain client data.

## Frontmatter contract (drafts)

```yaml
---
title: "<H1 / post title>"
slug: "<url-slug>"
meta_title: "<≤60 chars>"
meta_description: "<≤155 chars>"
primary_keyword: "<keyword>"
secondary_keywords: ["<kw>", "<kw>"]
categories: ["<category>"]
tags: ["<tag>"]
status: draft        # draft | publish
schema: ["Article"]  # Article | FAQPage | HowTo | BreadcrumbList
---
```

## References

- `references/seo-checklist.md` — on-page SEO checklist used by `/press:audit`
- `references/geo-citability.md` — GEO citability rubric used by `geo-optimizer`
- `references/wordpress-publishing.md` — REST API field map and publishing steps
