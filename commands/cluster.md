---
description: Plan a pillar + supporting-article topic cluster with an internal-link map
argument-hint: <topic>
---

# /press:cluster

Design a hub-and-spoke content cluster so a set of articles reinforce each
other's authority.

## Input
- `$ARGUMENTS` — the broad pillar topic.

## Steps
1. **Pillar page.** Define one comprehensive pillar targeting the head keyword.
2. **Supporting articles.** Identify 6–12 spoke topics, each targeting a
   long-tail keyword and a distinct search intent. Avoid keyword cannibalization
   (no two articles targeting the same primary keyword).
3. **Internal-link matrix.** Every spoke links up to the pillar with descriptive
   anchor text; the pillar links down to each spoke; related spokes cross-link
   where contextually relevant.
4. **Priority order.** Sequence by opportunity (intent value × gap × feasibility).

## Output
Save to `research/cluster-<slug>.md`:

```markdown
# Cluster: <pillar topic>
## Pillar
- <title> — head keyword — /url-slug
## Spokes
| # | Title | Primary keyword | Intent | Links to |
|---|-------|-----------------|--------|----------|
## Internal-link map
<spoke → pillar, pillar → spokes, spoke ↔ spoke>
## Build order (priority)
```

Recommend running `/press:write` on the pillar first, then each spoke.
