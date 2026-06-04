# PressRank

**The AI article engine for WordPress. Research → Write → Optimize (SEO + GEO) → Publish — all from Claude Code.**

[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-compatible-purple)](https://claude.ai/code)
[![Skills](https://img.shields.io/badge/skills-7-blue)](#skills)
[![Commands](https://img.shields.io/badge/commands-8-orange)](#commands)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](CONTRIBUTING.md)

PressRank is a [Claude Code](https://claude.ai/code) plugin built for one job done well: **publishing SEO- and GEO-optimized articles to WordPress.** It bundles 7 auto-activating skills and 8 slash commands that take a topic from keyword research to a published, schema-marked, internally-linked post — without leaving your editor.

> **SEO** gets your article ranked in Google. **GEO** (Generative Engine Optimization) gets it cited by ChatGPT, Perplexity, and Google AI Overviews. PressRank optimizes for both in the same pass.

---

## Why PressRank

- **WordPress-native.** Output maps cleanly to the WordPress REST API — title, slug, excerpt, Yoast/Rank Math meta, categories, tags, and featured-image alt text. No copy-paste reformatting.
- **SEO + GEO in one pass.** Every draft is structured for search ranking *and* AI citability: answer-first paragraphs, scannable headers, entities, and quotable stats.
- **Zero required dependencies.** Pure Markdown skills and commands. Connect DataForSEO, GA4, or Search Console when you want live data — everything degrades gracefully without them.
- **No secrets in the repo.** Credentials live in your local `.env` (see [`templates/.env.example`](templates/.env.example)); the plugin never ships keys.

---

## Quick start in 60 seconds

1. **Install** (Claude Code):
   ```
   /plugin marketplace add VUVAX/press-rank
   /plugin install press-rank
   ```
   Or clone into your skills folder:
   ```bash
   git clone https://github.com/VUVAX/press-rank.git ~/.claude/skills/press-rank
   ```

2. **Write your first article** — a skill auto-activates from plain language:
   ```
   Write a WordPress article about "best ergonomic office chairs" targeting that keyword
   ```

3. **Or run the full pipeline with commands:**
   ```
   /press:research best ergonomic office chairs
   /press:write best ergonomic office chairs
   /press:optimize drafts/best-ergonomic-office-chairs.md
   /press:publish drafts/best-ergonomic-office-chairs.md
   ```

---

## The pipeline

```
 RESEARCH         WRITE            OPTIMIZE          PUBLISH
 ─────────        ─────────        ─────────         ─────────
 Keywords         Draft            On-page SEO       Yoast/RankMath meta
 SERP intent      Outline          GEO citability    JSON-LD schema
 Competitor gap   Headers          Internal links    Categories + tags
 Entities         Snippet targets  Meta + schema     WordPress REST push

 QUALITY GATE ─────────────────────────────────────────────────────
 SEO score (0-100) · GEO citability score · publish-ready checklist
```

---

## Commands

One-shot tasks with explicit input and structured output. Invoke with `/press:`.

| Command | What it does |
|---------|-------------|
| [`/press:research <topic>`](commands/research.md) | Keyword + SERP intent + competitor-gap brief, saved to `research/` |
| [`/press:write <topic>`](commands/write.md) | Full SEO + GEO article draft, saved to `drafts/` |
| [`/press:optimize <file>`](commands/optimize.md) | Final on-page + GEO polish pass with a scored report |
| [`/press:meta <file|URL>`](commands/meta.md) | Title tag, meta description, slug, and OG tags |
| [`/press:schema <file|URL>`](commands/schema.md) | Generate JSON-LD (Article, FAQ, HowTo, Breadcrumb) |
| [`/press:cluster <topic>`](commands/cluster.md) | Pillar + supporting-article topic cluster with internal-link map |
| [`/press:audit <file|URL>`](commands/audit.md) | Content health audit: SEO score, GEO score, fix list |
| [`/press:publish <file>`](commands/publish.md) | Push to WordPress via REST API with full metadata |

---

## Skills

Auto-activate from natural language — no command needed.

| Skill | What it does |
|-------|-------------|
| [wp-article-writer](skills/wp-article-writer/SKILL.md) | Write WordPress-ready articles with search-intent structure and snippet targeting |
| [keyword-mapper](skills/keyword-mapper/SKILL.md) | Map primary, secondary, and semantic keywords across the outline |
| [geo-optimizer](skills/geo-optimizer/SKILL.md) | Make content quotable and citable by AI answer engines |
| [meta-yoast](skills/meta-yoast/SKILL.md) | Generate Yoast/Rank Math-compatible title and meta description |
| [schema-builder](skills/schema-builder/SKILL.md) | Build valid JSON-LD structured data for rich results |
| [internal-linker](skills/internal-linker/SKILL.md) | Suggest contextual internal links and fix orphan pages |
| [content-refresher](skills/content-refresher/SKILL.md) | Update declining posts with fresh stats, GEO, and re-publish strategy |

---

## Recommended workflow

```mermaid
graph TD
    A[Topic] --> B["/press:research"]
    B --> C["/press:cluster (optional)"]
    C --> D["/press:write"]
    D --> E["/press:optimize"]
    E --> F["/press:meta + /press:schema"]
    F --> G["/press:audit — quality gate"]
    G --> H{SEO + GEO score OK?}
    H -->|Yes| I["/press:publish"]
    H -->|No| D
    I --> J[Monitor & content-refresher]
```

---

## Connecting live data (optional)

PressRank works fully offline with your own inputs. To pull live metrics, set values in a local `.env` (copy [`templates/.env.example`](templates/.env.example)):

| Integration | Used for |
|-------------|----------|
| WordPress REST API | Publishing drafts, fetching existing posts |
| DataForSEO | Live SERP positions, keyword volume + difficulty |
| Google Search Console | Impressions, clicks, ranking queries |
| Google Analytics 4 | Traffic and engagement for content-refresher priorities |

**Your `.env` is git-ignored.** Never commit credentials. See [SECURITY.md](SECURITY.md).

---

## Templates

- [`templates/article-howto.md`](templates/article-howto.md) — How-to / tutorial structure
- [`templates/article-listicle.md`](templates/article-listicle.md) — Listicle / "best of" structure
- [`templates/schema/article.json`](templates/schema/article.json) · [`faq.json`](templates/schema/faq.json) · [`howto.json`](templates/schema/howto.json)
- [`templates/.env.example`](templates/.env.example) — credential template (no real keys)

## Examples

- [`examples/sample-brief.md`](examples/sample-brief.md) — a generated research brief
- [`examples/sample-article.md`](examples/sample-article.md) — a generated, optimized draft

---

## Contributing

PRs welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). Found a bug or want a feature? [Open an issue](https://github.com/VUVAX/press-rank/issues/new/choose).

## Disclaimer

PressRank assists with SEO and GEO workflows but does not guarantee rankings, AI citations, or traffic. Outcomes depend on many factors outside this tool. Review AI-generated drafts before publishing.

## License

[MIT](LICENSE) © PressRank contributors
