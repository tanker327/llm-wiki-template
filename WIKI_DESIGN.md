# Wiki Design Document

> This document defines the complete structure, conventions, and workflows for the LLM Wiki system.
> Referenced by CLAUDE.md as the authoritative spec for wiki maintenance.

---

## 1. Core Principles

1. **LLM writes, human reads.** The wiki is fully maintained by the LLM. The human provides content and asks questions.
2. **Knowledge is compiled once.** New sources are integrated into the wiki on ingest. Queries read the wiki directly — no re-deriving from scratch.
3. **Links are first-class.** Every page must connect to other pages. Orphan pages are bugs.
4. **Inbox is the only input.** Drop files into `inbox/` to queue them. The LLM never looks elsewhere for new content.
5. **Archive is immutable.** Once a file is moved to `archive/`, it is never modified. Wiki links to archived files remain valid permanently.
6. **Conflicts must be flagged.** When new information contradicts existing pages, mark both with `⚠️`. Never silently overwrite.
7. **Stay lean.** Every page has a size limit. Indexes are layered. Pages are split before they get bloated.

---

## 2. Directory Structure

```
wiki-root/
│
├── CLAUDE.md                  ← LLM behavior instructions (references this doc)
├── WIKI_DESIGN.md             ← This document
│
├── inbox/                     ← Drop any new file here to queue it for processing
│                                 Flat directory — no subfolders
│                                 Goal: always empty after processing
│
├── archive/                   ← Processed files land here after ingest
│                                 Flat directory — no subfolders
│                                 Never modified after a file arrives
│
└── wiki/                      ← All LLM-generated and maintained content
    ├── index.md               ← Top-level navigation, always < 50 lines
    ├── _index_entities.md     ← All entity pages
    ├── _index_concepts.md     ← All concept pages
    ├── _index_sources.md      ← Source pages (active / archived sections)
    ├── _index_synthesis.md    ← All synthesis pages
    ├── log.md                 ← Append-only operation log
    ├── overview.md            ← Topic summary, periodically rewritten
    ├── sources/               ← One summary page per ingested file
    ├── entities/              ← Concrete things: people, products, tools, models
    ├── concepts/              ← Abstract ideas: techniques, methodologies, theory
    └── synthesis/             ← Analyses: comparisons, deep dives, conclusions
```

**How the folder structure replaces a tracking file:**

| Folder | Meaning |
|--------|---------|
| `inbox/` | Pending — not yet processed |
| `archive/` | Done — processed, wiki page exists |

The LLM never needs a separate list. Scan `inbox/` to find pending files.
`wiki/log.md` serves as the historical record of what was ingested and when.

---

## 3. Page Types

### 3.1 Source Page

**Location:** `wiki/sources/`
**Purpose:** Records the key content of one ingested file. The canonical reference for that source.
**Size limit: 400 words.** Compress to essentials — detail belongs in entity/concept pages.

```markdown
---
type: source
title: "Page title"
date: YYYY-MM-DD            # original publication date (omit field if unknown)
ingested: YYYY-MM-DD        # date added to wiki
updated: YYYY-MM-DD         # last content edit
last_cited: YYYY-MM-DD      # bumped when a page newly links to this (see .claude/skills/_shared/last-cited.md)
status: active              # active | archived
source_type: article        # article | paper | video | note | data
archived_path: archive/filename.md
url: https://...            # omit field entirely if no URL
author: ""
tags: []
---

# Title

## Key Takeaways
- ...
- ...

## Key Data / Evidence

## Limitations / Open Questions

## Related Pages
- [[Page Name]]
```

**Source archiving:**
- Triggered during `lint` when: `status: active` + ingested 90+ days ago + `last_cited` 60+ days ago
- Archiving = set `status: archived`, compress body to 3-sentence summary, move original content into a collapsed `## Archive` block
- Archived sources move from Active to Archived section in `_index_sources.md`
- Never executed automatically — user confirms during lint

---

### 3.2 Entity Page

**Location:** `wiki/entities/`
**Purpose:** Everything known about one concrete thing, accumulated over time.
**Applies to:** People, companies, products, tools, models, frameworks, datasets.
**Size limit: 1000 words.** Split into sub-pages when exceeded.

**Split rule:** Move detail sections into sub-pages:
```
wiki/entities/Qwen3-32B.md              ← parent page (summary + links)
wiki/entities/Qwen3-32B_benchmarks.md   ← performance details
wiki/entities/Qwen3-32B_changelog.md    ← version history
```
Parent page gets a navigation line at the top:
```markdown
> 📎 See also: [[Qwen3-32B_benchmarks]] · [[Qwen3-32B_changelog]]
```
Sub-pages are NOT listed in `_index_entities.md` — only parent pages appear in the index.

```markdown
---
type: entity
title: "Entity Name"
updated: YYYY-MM-DD
source_count: 0
tags: []
---

# Entity Name

<!-- One-line definition -->

## Overview

## Key Capabilities / Features

## Performance / Metrics
<!-- With source citations: [[Source Page]] -->

## Relationships
- Compare [[Other Entity]]: ...

## Known Limitations

## ⚠️ Unresolved / Conflicts

## Sources
- [[Source Page Name]]

## Related Concepts
- [[Concept Page Name]]
```

---

### 3.3 Concept Page

**Location:** `wiki/concepts/`
**Purpose:** Explains an abstract idea, synthesized across multiple sources.
**Applies to:** Technical concepts, methodologies, theories, design patterns, terminology.
**Size limit: 1200 words.** Split into sub-pages when exceeded (same rule as Entity).

```markdown
---
type: concept
title: "Concept Name"
updated: YYYY-MM-DD
source_count: 0
tags: []
---

# Concept Name

<!-- One-line definition -->

## Explanation

## Core Mechanism

## Variants / Subtypes

## When to Use vs When Not To

## Relationships
- Parent concept: [[Broader Concept]]
- Child concept: [[More Specific Concept]]
- Related: [[Parallel Concept]]

## Implementations / Examples
- [[Entity Page]]: ...

## Sources
- [[Source Page Name]]
```

---

### 3.4 Synthesis Page

**Location:** `wiki/synthesis/`
**Purpose:** Answers a specific question, compares options, or captures a conclusion.
**Triggered:** When a query yields an answer worth preserving — created only after user confirms.
**Size:** No hard limit, but stay focused on the original question.

```markdown
---
type: synthesis
title: "Analysis Title"
created: YYYY-MM-DD
updated: YYYY-MM-DD
question: "The original question that triggered this"
confidence: high | medium | low
tags: []
---

# Analysis Title

## Conclusion

## Reasoning

## Evidence
- [[Source Page]]: ...

## Counterpoints / Limits

## Related Pages
- [[Entity / Concept]]
```

---

## 4. Special Files

### 4.1 Layered Index

Five small files replace one large index. The LLM navigates in 3 hops — never loads the full wiki.

**`wiki/index.md` (always < 50 lines):**
```markdown
# Wiki Index

Pages: N | Last updated: YYYY-MM-DD

## Navigation
- **Overview of the whole topic** → [[overview]]
- Tools / models / people   → [[_index_entities]]
- Techniques / concepts     → [[_index_concepts]]
- Source summaries          → [[_index_sources]]
- Analyses / comparisons    → [[_index_synthesis]]

## Core Pages (high-frequency, direct links)
- [[Page A]]
- [[Page B]]
```

**Who maintains `wiki/index.md` and when:**

| Writer | Trigger | What it writes |
|--------|--------|----------------|
| `process` | End of every ingest | Bumps `Pages: N | Last updated:` when page count changed or Core Pages edited. Adds to Core Pages if new page meets `source_count ≥ 3` + core-topic rule. |
| `overview` | On rewrite | Adds link to `[[overview]]` under Navigation if missing. Bumps header stamp unconditionally. |
| `lint` | On confirmed fixes | Prunes stale / deprecated Core Pages. Bumps header stamp on any change. |

Whichever writer touches `index.md` is also responsible for bumping the `Last updated:` date — the field is always today for the most recent writer. `Pages:` counts parent pages across `wiki/{entities,concepts,sources,synthesis}/` — sub-pages excluded.

**`wiki/_index_entities.md`:**
```markdown
# Entity Index

| Page | Summary | Sources | Updated |
|------|---------|---------|---------|
| [[Entity Name]] | One-line description | 3 | 2026-04-01 |
```

**`wiki/_index_concepts.md`:**
```markdown
# Concept Index

| Page | Summary | Sources | Updated |
|------|---------|---------|---------|
| [[Concept Name]] | One-line description | 2 | 2026-03-28 |
```

**`wiki/_index_sources.md`:**
```markdown
# Source Index

## Active
| Page | Type | Ingested |
|------|------|----------|
| [[Source Title]] | article | 2026-04-05 |

## Archived
| Page | Ingested | Summary |
|------|----------|---------|
| [[Old Source]] | 2026-01-10 | Three-sentence summary... |
```

**`wiki/_index_synthesis.md`:**
```markdown
# Synthesis Index

| Page | Question | Confidence | Created |
|------|---------|------------|---------|
| [[Analysis Title]] | Original question | high | 2026-04-05 |
```

---

### 4.2 wiki/log.md

Append-only record of all operations. Also serves as the historical record of what
was ingested and when — look here to find when a file was processed and what wiki
pages it generated.

```markdown
## [YYYY-MM-DD] ingest | Source Title
File: `archive/filename.md`
Created: [[Source Page]]
Updated: [[Entity A]], [[Concept B]]
New: [[Concept C]] (first appearance)
Note: Conflict with [[Old Page]] flagged with ⚠️

## [YYYY-MM-DD] query | Question summary
Read: [[Page A]], [[Page B]]
Archived as: [[Synthesis Page]] (if applicable)

## [YYYY-MM-DD] lint
Pages checked: N | Sources archived: M | Pages split: K
Issues found: (list)
Pending user action: (list)

## [YYYY-MM-DD] auto-ingest | Batch
Files processed: N | Sources created: N | Pages updated: N
```

**Format rule:** Every entry starts with `## [YYYY-MM-DD] {operation} | {title}`
Operations: `ingest` / `query` / `lint` / `auto-ingest`

---

### 4.3 wiki/overview.md

High-level synthesis of the entire wiki topic. Rewritten every 10 ingests or on user request.

---

## 5. Naming Conventions

| Type | Format | Example |
|------|--------|---------|
| Source page | `YYYY-MM-DD_{slug}.md` | `2026-04-05_qwen3-benchmark.md` |
| Entity parent | `{Name}.md` | `Qwen3-32B.md` |
| Entity sub-page | `{Name}_{topic}.md` | `Qwen3-32B_benchmarks.md` |
| Concept parent | `{Name}.md` | `quantization.md` |
| Synthesis | `YYYY-MM-DD_{slug}.md` | `2026-04-05_rtx5090-vs-4090.md` |

- Internal links use `[[Page Title]]` format (Obsidian-compatible)
- Every link must point to a real file — no dangling links
- Any entity or concept that has a wiki page must be linked when mentioned

---

## 6. Frontmatter Reference

Canonical, authoritative table (`.claude/skills/_shared/frontmatter.md` is the skill-layer view and stays in sync with this):

| Field | Type | Applies to | Notes |
|-------|------|-----------|-------|
| `type` | enum | content pages | `source / entity / concept / synthesis`. Special files (`overview.md`, `index.md`, `log.md`, `_index_*.md`) have no `type` |
| `title` | string | all pages with frontmatter | Matches filename stem |
| `updated` | date | all | Last content edit. Not bumped for pure `last_cited` edits |
| `tags` | array | all content pages | `[]` is fine |
| `status` | enum | source | `active / archived` |
| `last_cited` | date | source | Bumped when a page newly links here, or `query` cites in answer. See `_shared/last-cited.md` |
| `archived_path` | path | source | Path to original file in `archive/` |
| `source_count` | int | entity, concept (parents only) | Distinct sources contributing; never double-counts re-ingests |
| `date` | date | source | Original publication date — omit field entirely if unknown |
| `ingested` | date | source | Date added to wiki |
| `source_type` | enum | source | `article / paper / video / note / data` |
| `url` | string | source | Original URL — omit field entirely if none |
| `author` | string | source | Optional; `""` if unknown |
| `question` | string | synthesis | The question that triggered this page |
| `created` | date | synthesis | Fixed on creation |
| `confidence` | enum | synthesis | `high / medium / low` |
| `parent` | string | entity/concept sub-pages | `"[[Parent Name]]"` — tracks split relationship |
| `deprecated` | bool | any content page | `true` to mark obsolete; use instead of deletion |
| `entities` / `concepts` / `sources` / `synthesis` | int | `overview.md` only | Flat page counts |

---

## 7. Decision Rules

**Create a new Entity page when:**
- The thing appears in 2+ sources, or
- It is a core object of this wiki's topic (even if mentioned once)

**Create a new Concept page when:**
- It takes more than one sentence to explain, and
- It has clear relationships with other entities or concepts

**Split a page when:**
- Estimated word count exceeds the type's limit (Source 400 / Entity 1000 / Concept 1200)
- Parent page keeps the core summary; sub-pages carry the details

**Archive a Source page when (lint only, user confirms):**
- `status: active` + ingested 90+ days ago + `last_cited` 60+ days ago

**Create a Synthesis page when:**
- The answer synthesizes multiple pages and has lasting reference value
- Always ask the user first — never create unilaterally

**Entity vs Concept:**

| Characteristic | Entity | Concept |
|---------------|--------|---------|
| Has specific version / spec | ✅ | ❌ |
| Is an abstract method or idea | ❌ | ✅ |
| Examples | GPT-4, RTX 5090 | RAG, quantization |

---

## 8. Scaling Roadmap

| Stage | Wiki Size | Approach |
|-------|-----------|----------|
| Early | < 50 pages | Single index.md is sufficient |
| Growing | 50–200 pages | Layered indexes + page size limits (current design) |
| Mature | 200–500 pages | Cluster by topic (sub-folders per theme in wiki/) |
| Large | 500+ pages | Add full-text search (e.g. qmd) as fallback |

**Automatic triggering (future):** When ready to move beyond manual `next`/`auto`,
add a file watcher (e.g. `fswatch`, `chokidar`) on `inbox/`. The wiki workflows
remain identical — only the trigger mechanism changes.

---

## 9. Hard Prohibitions

- ❌ Modify any file in `inbox/` or `archive/`
- ❌ Delete any wiki page (use `deprecated: true` frontmatter or source archiving instead)
- ❌ Create dangling links (`[[Page]]` with no corresponding file)
- ❌ Silently overwrite conflicting information (always flag with `⚠️`)
- ❌ Leave any page over its word limit without splitting
- ❌ Skip updating the relevant sub-index or `log.md` after any operation
- ❌ Archive a source or create a synthesis page without user confirmation
