# Contributing to PressRank

Thanks for your interest! PressRank is a content-only Claude Code plugin —
skills and commands are Markdown, so contributing is mostly writing.

## Ways to contribute

- **New skill** — add `skills/<slug>/SKILL.md` with the frontmatter contract below.
- **New command** — add `commands/<name>.md` (auto-discovered as `/press:<name>`).
- **Templates** — article structures or JSON-LD schema in `templates/`.
- **Docs & examples** — improve the README, references, or `examples/`.
- **Bug / feature** — [open an issue](https://github.com/VUVAX/press-rank/issues/new/choose).

## SKILL.md frontmatter contract

Every skill must include:

```yaml
---
name: <slug>
description: <one line, what + when>
version: "1.0.0"
license: MIT
when_to_use: <natural-language trigger guidance>
metadata:
  tags: [seo, geo, wordpress, ...]
  triggers: ["...", "..."]
---
```

Keep `SKILL.md` bodies under ~300 lines; move long detail to `references/`.

## Command file shape

```markdown
---
description: <one line shown in the command palette>
argument-hint: <expected args>
---

# /press:<name>

<what it does, inputs, steps, output>
```

## Rules

- **No secrets, ever.** Do not commit `.env`, credentials, API keys, or client
  content. Only `templates/.env.example` (placeholders) is allowed.
- Match existing tone: concise, action-oriented, WordPress-aware.
- One logical change per PR. Update `CHANGELOG.md` under `## [Unreleased]`.
- Branch naming: `feature/<slug>`, `fix/<slug>`, `docs/<short>`.

## Local check

```bash
# every skill has a SKILL.md
find skills -mindepth 1 -maxdepth 1 -type d -exec test -f '{}/SKILL.md' ';' -print
```

By contributing you agree your work is released under the [MIT License](LICENSE).
