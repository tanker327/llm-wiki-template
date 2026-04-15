---
name: overview
description: Rewrites `wiki/overview.md` — the high-level synthesis of the entire wiki topic — from scratch based on the current state of the wiki. Use this skill whenever the user says "update overview", "refresh overview", "rewrite overview", or asks for a fresh top-level summary of what the whole wiki covers. For "what does the wiki cover?"-style questions, use `query` first (it reads the existing overview if present); only invoke this skill when the user explicitly wants the overview rewritten.
---

# Wiki Overview (update overview)

Rewrite `wiki/overview.md` so it reflects the current state of the wiki. This is a periodic synthesis — not a per-ingest update — meant to answer "what does this wiki know right now?" on one page.

The overview is **reconstructed from scratch** each time. Don't try to diff and patch — read the indexes, read the core pages, write a fresh synthesis. The one exception: preserve the existing topic-framing paragraph verbatim (see Step 4).

`overview.md` is a **special file** like `index.md` and `log.md` — it's not indexed by any sub-index, and `lint` exempts it from orphan detection. Step 5 still adds a link to it from `wiki/index.md` because it's the user's main entry point, not because the orphan rule requires it.

---

## Workflow

### Step 1 — Read the index layer
Read `wiki/index.md` and the four sub-indexes:
- `wiki/_index_entities.md`
- `wiki/_index_concepts.md`
- `wiki/_index_sources.md` (Active section — archived sources are less central)
- `wiki/_index_synthesis.md`

Count pages by type **from the filesystem**, not from sub-index rows — the filesystem is the source of truth; sub-indexes can drift (lint handles that). List files in each of `wiki/{entities,concepts,sources,synthesis}/`. For entities and concepts, count parent pages only (sub-pages contain `_` in the stem after the name — e.g., `Qwen3-32B_benchmarks.md` is a sub-page).

Identify the load-bearing pages from sub-index rows by `source_count` descending. These are the wiki's center of gravity.

### Step 2 — Read the core pages
From `wiki/index.md` Core Pages, read each listed page. If Core Pages is empty or has fewer than 3 entries, supplement by reading the top 3–5 entities and concepts by `source_count`. For ties at the same `source_count`, break by `updated` date (most recent first), then alphabetical.

**Don't load everything.** A dozen targeted pages is enough. Themes come from the index view plus these focused reads, not from a full wiki scan.

### Step 3 — Read the existing overview (if any)
Read `wiki/overview.md` if it exists. Purpose: capture the existing topic-framing paragraph so you can preserve it verbatim (see Step 4). Also note which themes were present before — they may or may not still fit.

**First-run case:** if `wiki/overview.md` doesn't exist, skip this step. You'll write the topic-framing paragraph fresh in Step 4.

### Step 4 — Write the new overview

Replace `wiki/overview.md` entirely.

**Frontmatter** is flat to match the rest of the wiki (WIKI_DESIGN §6):

```markdown
---
title: "Wiki Overview"
updated: YYYY-MM-DD
entities: N
concepts: N
sources: N
synthesis: N
---
```

No `type` field — WIKI_DESIGN §6 enumerates valid types (source/entity/concept/synthesis); `overview` isn't one, and like `index.md` and `log.md` this file doesn't need a type. Counts are flat top-level keys (not nested under `page_counts:`) to keep frontmatter parsers happy.

**Body structure:**

```markdown
# Wiki Overview

<!-- TOPIC-FRAMING PARAGRAPH — see instructions below this template. -->

## What's in here

### Theme A
Brief prose pulling together the key [[Entity]] and [[Concept]] pages under this
theme, what the wiki has accumulated about them, and how they relate.

### Theme B
...

## Key entities
- [[Entity 1]] — one-line description
- [[Entity 2]] — one-line description
(5–8 total)

## Key concepts
- [[Concept 1]] — one-line description
(5–8 total)

## Recent synthesis
- [[2026-04-14 synthesis title]] — the question it answered
(last 3–5 synthesis pages by `created` date, most recent first; omit the
 section if none exist)

## Open questions / gaps
- ...

## How to navigate
- Entities   → [[_index_entities]]
- Concepts   → [[_index_concepts]]
- Sources    → [[_index_sources]]
- Synthesis  → [[_index_synthesis]]
```

**Topic-framing paragraph rules:**
- If a prior overview exists: copy the existing opening paragraph **verbatim**. Do not paraphrase or "improve" it. This paragraph is the wiki's identity and it must be stable across rewrites.
- The one exception: if the user's message includes an explicit redirection (e.g., "the wiki is now about X, not Y"), replace the paragraph per the user's guidance and flag the change in your report.
- If no prior overview exists (first run): write a 2–3 sentence framing based on what the wiki actually contains (inferred from Core Pages and the top-source-count entities/concepts). Keep it short — it'll be preserved in every subsequent rewrite.

**Themes identification:**
Themes come from clustering the top entities and concepts you read in Step 2. Cluster by:
1. Shared tags (same value in the `tags:` frontmatter array)
2. Mutual `## Relationships` links (entities/concepts that reference each other)
3. Shared sources (pages that cite overlapping `[[Source]]` links)

Aim for 3–5 themes. Every page you read in Step 2 should fit into exactly one theme — if a page doesn't fit any, either a theme is missing or the page is genuinely outlier content (mention it in Open questions / gaps).

**Open questions / gaps:**
Pull from two signals:
1. `⚠️` markers — grep content pages for `⚠️`; every unresolved conflict is a candidate.
2. Undeveloped-reference signals from recent lint entries — read the last 3 `lint` entries in `log.md` (in the `<details>` blocks) for flagged concept/entity gaps.
If neither yields anything, omit the section entirely.

### Step 5 — Update `wiki/index.md`
Read `wiki/index.md`. Make two edits if needed:

1. **Add link to overview** (if missing) under the Navigation section, so the user can navigate to it from the index:
   ```markdown
   ## Navigation
   - **Overview of the whole topic** → [[overview]]
   - Tools / models / people   → [[_index_entities]]
   - ...
   ```

2. **Refresh the header stamp** — `Pages: N | Last updated: YYYY-MM-DD`. Set `Last updated:` to today (you just rewrote an indexed artifact). Verify `Pages: N` matches the parent-page count you computed in Step 1; if not, fix it.

### Step 6 — Log it
Append to `wiki/log.md` per `../_shared/log-format.md`:

```markdown
## [YYYY-MM-DD] overview | Rewritten
Page counts: entities N | concepts N | sources N | synthesis N
```

If `wiki/log.md` doesn't exist, create it empty first.

### Step 7 — Report
```
✅ Overview rewritten.
Page counts: N entities · N concepts · N sources · N synthesis
File: wiki/overview.md
Topic-framing paragraph: (preserved | newly written | redirected per user instruction)
```

---

## When to rewrite (proactive)

The overview is "soft stale" after ~10 ingests. Good triggers:
- User asks "what does this wiki cover?" AND the existing overview was last updated 10+ ingests ago (use `query` first — it'll point the user here if appropriate).
- A `lint` run flagged the overview as stale.
- After a burst of ingests in a new subtopic that wasn't covered before.

Don't rewrite on every session. ~10 ingests apart is the right cadence.

---

## Hard constraints

- **Full rewrite, not patch.** The workflow reads fresh and writes fresh. Patching drifts.
- **Preserve the topic-framing paragraph verbatim** unless the user explicitly redirected the wiki's focus. Themes rewrite, framing stays.
- **Don't load everything.** Index + core pages + top-source-count entities/concepts. At scale (100+ pages), do one narrow read per theme; don't page through the whole wiki.
- **Cite `[[Pages]]`** in the prose so the overview doubles as navigation.
- **Keep it one page.** If the body exceeds ~2 screens, trim. Synthesis, not table of contents.
- **Flat frontmatter, no `type` field.** Matches how special files (`index.md`, `log.md`) are handled.
- **Wire overview into `index.md`** (Step 5) so it isn't orphaned.
- **Append to `wiki/log.md`** — overview rewrites are loggable.

## References

- `../_shared/log-format.md` — canonical log format.
- `../_shared/frontmatter.md` — canonical frontmatter fields (overview section explains the flat counts and missing `type`).
