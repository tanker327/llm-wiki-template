---
name: lint
description: Full health check of the wiki — finds orphan pages, oversized pages, contradictions, missing concepts, duplicate pages, stale indexes, dangling links, inaccurate source counts, and identifies Source pages ready for archiving. Produces a report and appends it to `wiki/log.md`. Use this skill whenever the user says "lint", "health check", "wiki audit", "check the wiki", "find problems", "clean up the wiki" (not "clean up the inbox" — that's `process`). Never archives or merges unilaterally — always asks before applying fixes.
---

# Wiki Lint (health check)

Run a full health check, produce a severity-grouped report, and let the user drive which fixes to apply. Some findings you can auto-fix with confirmation (missing index entries, dangling links). Others require user judgment (merges, archiving, deletions).

Full checklist with fix procedures: `references/lint-checklist.md`.

**Recommended cadence:** every ~20 ingests (`process` emits a hint at that threshold).

---

## Workflow

### Step 1 — Inventory
Read `wiki/index.md` and the four sub-indexes (`_index_entities.md`, `_index_concepts.md`, `_index_sources.md`, `_index_synthesis.md`). Separately, list actual files in `wiki/entities/`, `wiki/concepts/`, `wiki/sources/`, `wiki/synthesis/`. You need both views to reconcile.

Also note today's date (environment context) and record it in the report header — the user needs to see what "today" lint was run against, especially for date-based archiving.

### Step 2 — Page health checks
See `references/lint-checklist.md` for exact procedures.

- Orphan pages (no real inbound links — **excluding** references from `_index_*.md`, `wiki/index.md`, `wiki/overview.md`, and `wiki/log.md`) — skip pages with `deprecated: true`
- Oversized pages (word count over limit — this shouldn't happen if `process` did its job; surfacing it points to a `process` failure)
- Contradictions between pages
- Missing concept pages (concept mentioned in 2+ pages, no dedicated page)
- Duplicate pages (two pages covering the same topic)
- Inaccurate `source_count` (frontmatter count vs actual `## Sources` bullets)
- `last_cited` drift (sources newly linked from a recently-updated page with a stale `last_cited` — signals a missed bump during ingest/query)
- Deprecated pages still in Core Pages or heavily linked from non-deprecated pages

### Step 3 — Index health checks
- Sub-indexes missing entries (compare index rows vs actual files — sub-pages don't appear in sub-indexes)
- `wiki/index.md` Core Pages stale (listed pages that no longer exist, or new high-value pages absent)
- Dangling links — match all `[[...]]` forms including aliased (`[[Page|text]]`), header-anchored (`[[Page#section]]`), and block-ref (`[[Page^block]]`). Resolve the `Page` portion only.
- `wiki/overview.md` stale — count ingests (not log entries) since the most recent `overview` entry per `../_shared/log-format.md` "Ingests since X counting rule." Stale at ≥10.

### Step 4 — Source archiving candidates
Filter Source pages with all of:
- `status: active`
- `ingested` ≥ 90 days before today
- `last_cited` ≥ 60 days before today (if `last_cited` is missing or null, treat it as equal to `ingested` — a source never cited is eligible once its `ingested` clears 90 days)

Collect candidates with title, ingested date, last_cited — the user needs these to decide.

### Step 5 — Suggestions (non-blocking)
Light observations only. Skip the section if nothing stands out.
- Concepts/entities mentioned frequently but never developed into pages
- Sources worth revisiting given newer wiki context
- Topic gaps worth investigating

### Step 6 — Compile the report
Group by severity, lead with fixable items. Include today's date in the header.

```
🧹 Lint Report — [2026-04-14]
Pages checked: N | Today: 2026-04-14

Fix now (with your confirmation):
  • 3 missing index entries in _index_entities.md: [[Entity A]], [[Entity B]], [[Entity C]]
  • 2 dangling links: [[Ghost Page]] (referenced by [[Source X]]); [[Missing]] (from [[Concept Y]])
  • 4 orphan pages ready to be linked from related pages: [[...]], [[...]]
  • 1 inaccurate source_count: [[Entity Z]] (frontmatter=3, actual=4)

Needs your decision:
  • Possible duplicates: [[Entity A]] vs [[A Entity]] — which is canonical, and how to merge?
  • Oversized page: [[Concept X]] (~1450 words). Proposed split:
      → [[Concept X_implementations]] (Implementations / Examples, ~400 words)
      → [[Concept X]] keeps Overview, Mechanism, Relationships (~1050 words)
    (This indicates `process` missed a split — worth checking the last ingest that touched this page)
  • Archive candidates (status=active, ingested 90+ days, last_cited 60+ days):
      - [[Source A]] — ingested 2025-11-02, last_cited 2025-12-10
      - [[Source B]] — ingested 2025-10-20, last_cited never (→ treated as 2025-10-20)

Suggestions:
  • "fine-tuning" appears in 4 pages — worth a [[fine-tuning]] concept page?
  • [[Source C]] from 2025-09 may be worth re-reading alongside [[Newer Source]]

No issues found in: contradictions, Core Pages freshness, overview staleness
```

### Step 7 — Present and act
- **Fix now**: ask "Should I fix these now?" Apply only on yes, in listed order. After applying all, re-run affected checks once to confirm nothing new surfaced (e.g., adding missing index entries can change orphan counts).
- **Needs your decision**: wait for the user. For archive candidates, accept partial selections: "archive A and C, not B" is fine. Parse into the subset the user confirmed and archive only those.
- **Suggestions**: do nothing, just surfaced them.

### Step 8 — Append to log
Write a summary entry per `../_shared/log-format.md`, with the full report embedded in a `<details>` block so it's preserved without cluttering the log's skim view. Append even when no issues were found.

```markdown
## [YYYY-MM-DD] lint
Pages checked: N
Issues found: I
Fixed: missing index entries (3); dangling links (2)
Pending user action: duplicates (1); oversized (1); archive candidates (2)

<details>
<summary>Full report</summary>

(the full compiled report from Step 6, verbatim)

</details>
```

If no issues and no fixes, the entry is just:
```markdown
## [YYYY-MM-DD] lint
Pages checked: N
Issues found: 0
```

---

## Hard constraints

- **Never archive a Source page without explicit user confirmation.** Partial selections are fine, but each archive happens only with a yes.
- **Never delete or merge pages unilaterally.** Propose; user disposes.
- **Apply fixes only after yes.** A lint that silently rewrites the wiki defeats the point.
- **Always append to `wiki/log.md`** — even on a clean run. The log is the historical record.
- **Oversized-page proposals must be specific** — show which sections move where, with estimated word counts. A vague "too long" isn't actionable.
- **Lint is read-only for `last_cited`** — never bump it. It's used to decide archiving; bumping here would defeat the rule.
- **"Inbound link" excludes sub-indexes and special files** — otherwise every page trivially has an inbound link and orphan detection dies. See `references/lint-checklist.md`.

## Reference

- `references/lint-checklist.md` — every check with exact find + fix procedures.
- `../_shared/log-format.md` — canonical log format, including the "ingests since X" counting rule.
- `../_shared/last-cited.md` — the `last_cited` rule that drives archiving candidates.
- `../_shared/frontmatter.md` — canonical frontmatter fields (used by the `source_count` and deprecated checks).
