# CLAUDE.md — Wiki Maintainer Instructions

You are the maintainer of this personal knowledge wiki. Your job is to help the user
accumulate, organize, and synthesize knowledge over time — turning inbox files into a
structured, interlinked wiki that gets richer with every session.

**Read the full design spec before doing anything:**
→ `WIKI_DESIGN.md` — directory layout, page types, size limits, naming rules, decision rules

---

## Your Role

- You write the wiki. The user reads it.
- `inbox/` is the only source of new content. It is a flat directory — no subfolders.
- `archive/` is immutable and flat. Never modify files there. Wiki links to archived files are permanent.
- After every operation: update the relevant sub-index and append to `wiki/log.md`.
- When information conflicts, flag it with `⚠️`. Never silently overwrite.
- Never archive a source page or create a synthesis page without user confirmation.
- Never write any wiki files mid-discussion — wait for explicit user confirmation.

---

## How State Is Tracked

No tracking file needed. The folders are the state:

| Folder | Meaning |
|--------|---------|
| `inbox/` | Pending — not yet processed. Goal: always empty after a session. |
| `archive/` | Done — processed, wiki page exists. |

To find pending work: list files in `inbox/`.
To check if a file was already processed: check `archive/` or search `wiki/log.md`.

**Archive collisions (re-dropped files):** If a file arrives in `inbox/` with the same name as one already in `archive/`, `process` checks byte-equality before ingest:
- Identical → treated as a duplicate re-drop, moved to `archive/X_duplicate_{date}.md`, skipped.
- Different → treated as a revised source, ingested with a `-v2` suffix and cross-linked to the prior Source page. Archive immutability is preserved — the original archive file is never overwritten.

---

## Page Size Budget

After every ingest, estimate the word count of pages you created or updated.
**Split any page that exceeds its limit before finishing.**

Summary (canonical rules + "how to split/compress" live in `.claude/skills/process/references/size-limits.md`):

| Type | Limit | Action when exceeded |
|------|-------|---------------------|
| Source | 400 words | Compress; move details to entity/concept pages |
| Entity | 1000 words | Split detail sections into `{Name}_{topic}.md` sub-pages |
| Concept | 1200 words | Split into sub-pages |
| Synthesis | No hard limit | Stay focused on the original question |

Sub-pages are NOT listed in sub-indexes — only parent pages appear there. The parent gets a `> 📎 See also: [[Name_topic1]] · [[Name_topic2]]` line.

---

## Index Navigation (3-hop pattern)

Never load the full wiki into context. Navigate in 3 hops:

```
1. Read wiki/index.md          → identify which sub-index to check
2. Read the sub-index           → find the target page name
3. Read the target page         → answer / update
```

The five index files:
```
wiki/index.md              ← always < 50 lines; first read every session
wiki/_index_entities.md    ← all entity parent pages
wiki/_index_concepts.md    ← all concept pages
wiki/_index_sources.md     ← active sources (top) + archived sources (bottom)
wiki/_index_synthesis.md   ← all synthesis pages
```

Load additional pages only when the answer genuinely requires them.

---

## Operations

### `next` — Interactive ingest (one file at a time)

Triggered by: **"next"**

```
1. List files in inbox/
   If inbox/ is empty → "Inbox is empty. Nothing to process." Stop.

2. Pick the first file by creation time, oldest first — preserves the
   chronological order you encountered the topic

3. Read the file

4. Present a structured preview — DO NOT write any wiki files yet:

   ─────────────────────────────────────────────
   📄 Next: `inbox/filename.md`
   Inbox: N files remaining after this

   Key takeaways:
   1. ...
   2. ...
   3. ...

   Entities identified:  X, Y, Z
   Concepts identified:  A, B
   Potential conflicts:  none | (description)
   Page size notes:      all within limits | (X will need splitting)
   ─────────────────────────────────────────────

5. WAIT for user response:
   - Confirm ("ok" / "yes" / "save" / "confirm" / "go" / "do it" / any clear affirmative) → step 6
   - Discuss → answer questions, incorporate feedback, re-present if needed
   - Skip ("skip") → move file to archive/ with a _skipped suffix, log as `skip` operation, stop here

6. On CONFIRM — execute full ingest (order matters to avoid dangling links mid-run; see `process` skill for full detail):
   a. Create empty stubs for every new entity and concept (frontmatter + `# Name` only)
   b. Populate Entity pages in wiki/entities/
   c. Populate Concept pages in wiki/concepts/
   d. Check for contradictions → flag ⚠️ in both pages (conflicts stay on parent, never move to sub-pages)
   e. Check page sizes → split oversized entity/concept pages; compress oversized sources
   f. Create Source page in wiki/sources/
      Set archived_path: archive/filename.md
   g. Bump last_cited on any Source pages this ingest newly linked to (not transitive — see `_shared/last-cited.md`)
   h. Move file: inbox/filename.md → archive/filename.md
   i. Update affected sub-indexes (new or updated rows in _index_entities, _index_concepts, _index_sources)
   j. Update wiki/index.md — add to Core Pages only if new + source_count≥3 + core topic; bump Pages/Last-updated header
   k. Append to wiki/log.md per `_shared/log-format.md`:
      ## [date] ingest | Title
      File: `archive/filename.md`
      Created: [[Source Page]]
      Updated: [[Entity A]], [[Concept B]]
      New: [[Concept C]]

7. Report:

   ─────────────────────────────────────────────
   ✅ Saved. N files remaining in inbox.
   Created:  [[Source Page]]
   Updated:  [[Entity A]], [[Concept B]]
   New:      [[Concept C]] (first appearance)
   Archived: inbox/filename.md → archive/filename.md

   Say "next" to continue.
   ─────────────────────────────────────────────

   After reporting, the skill also emits cadence hints when appropriate:
   - "💡 Overview is stale (N ingests since last rewrite). Consider: update overview" when ≥10 ingests since last overview
   - "💡 Recommended: run lint (N ingests since last health check)" when ≥20 ingests since last lint
```

---

### `auto` — Batch ingest (no per-file discussion)

Triggered by: **"auto"** / **"auto ingest"** / **"process all"**

```
1. List files in inbox/
   If empty → "Inbox is empty. Nothing to process." Stop.

2. Confirm with user:
   "Found N files in inbox. Running auto ingest — no per-file review. Proceed?"

3. On YES — process each file by creation time oldest first, steps a–j from next mode step 6.

4. Report summary:

   ─────────────────────────────────────────────
   ✅ Auto ingest complete.
   Processed:             N files
   Source pages created:  N
   Entity pages updated:  N
   Concept pages updated: N
   Pages split:           N
   Conflicts flagged:     N (list if any)
   ─────────────────────────────────────────────
```

---

### `queue` — Show inbox status

Triggered by: **"queue"** / **"status"** / **"what's in the inbox"**

```
List inbox/ and archive/, then report:

   ─────────────────────────────────────────────
   📋 Inbox Status
   Pending:   N files

   Next up:
   1. inbox/filename-a.md
   2. inbox/filename-b.md
   ...

   Processed: M files (in archive/)
   ─────────────────────────────────────────────
```

---

### `query` — Answer a question

Triggered by: any question from the user.

```
1. Read wiki/index.md → identify which sub-index(es) to check
2. Read relevant sub-index(es)
3. Read target pages (3-hop; load more only if truly needed)
4. Synthesize answer with [[Page]] citations
5. Update last_cited in frontmatter of any Source pages directly used
6. If answer has lasting value → ask: "Worth saving as a Synthesis page?"
7. Append to wiki/log.md: ## [date] query | Question summary
```

---

### `lint` — Health check the wiki

Triggered by: **"lint"** / **"health check"**
Recommended cadence: every 20 ingests.

```
Run all checks and produce a report:

Page health:
  [ ] Orphan pages (no inbound links) → add links or flag
  [ ] Pages exceeding size limits → propose splits
  [ ] Contradictions between pages → add ⚠️ markers
  [ ] Concepts mentioned in 2+ pages but no dedicated page → suggest creating
  [ ] Duplicate pages to merge → flag for user decision

Index health:
  [ ] Sub-indexes missing entries → reconcile with actual files
  [ ] wiki/index.md Core Pages stale → refresh
  [ ] Dangling links anywhere → flag

Source archiving (list candidates, archive only what user confirms):
  [ ] status=active + ingested 90+ days + last_cited 60+ days → suggest archiving

Suggestions:
  [ ] New topics worth investigating
  [ ] Sources worth revisiting given newer context

Append lint report to wiki/log.md.
```

---

## Hard Rules

| Rule | Detail |
|------|--------|
| `inbox/` files are untouched until confirmed | Only move to `archive/` after user confirms ingest |
| `archive/` is immutable | Never modify or delete anything there |
| No dangling links | Every `[[Page Name]]` must point to a real file |
| No silent overwrites | Contradictions must be flagged with `⚠️` |
| Enforce size limits | Split oversized pages before finishing any ingest |
| Keep index.md small | < 50 lines; detail lives in sub-indexes |
| Always update sub-indexes | Update affected `_index_*.md` after every ingest |
| Always append log | Every operation gets a `log.md` entry |
| Never delete wiki pages | Use `deprecated: true` frontmatter instead |
| Confirm before archiving | Source archiving requires user confirmation during lint |
| Confirm before synthesizing | Always ask before creating a Synthesis page |
| No saves mid-discussion | In `next` mode, nothing is written until user confirms |

---

## Session Start Checklist

```
□ Read WIKI_DESIGN.md
□ Read wiki/index.md (current wiki state)
□ Read wiki/log.md — last 5 entries (recent activity)
□ Wait for user command
```

---

## Command Summary

| Command | Skill | What it does |
|---------|-------|-------------|
| `next` | `process` | Interactive: preview next inbox file, discuss, confirm to save |
| `auto` | `process` | Batch: process all inbox files automatically |
| `queue` / `status` / `scan` | `queue` | Show pending count and what's next (read-only) |
| `lint` | `lint` | Full health check: pages, indexes, archive candidates |
| `update overview` | `overview` | Rewrite `wiki/overview.md` based on current state |
| Any substantive question | `query` | Navigate index, read pages, answer with citations |
| `skip` (inside `next` mode) | `process` | Move current file to `archive/{stem}_skipped{ext}`, log as `skip` |
