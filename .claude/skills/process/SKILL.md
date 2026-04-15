---
name: process
description: Ingests files from the wiki `inbox/` into structured wiki pages (sources, entities, concepts). Use this skill whenever the user wants to process inbox files, run an ingest, or says "next", "auto", "auto ingest", "process all", "process inbox", "ingest", "start processing", "what's next", "go", "do it", or "ship it" in the context of a pending inbox file. Handles both interactive one-at-a-time (`next`) and batch (`auto`) modes, updates sub-indexes, moves files to `archive/`, splits oversized pages, and flags conflicts.
---

# Wiki Ingest (process)

Ingest files from `inbox/` into the wiki. Two modes:

- **`next`** — interactive, one file at a time. Preview first, wait for user confirmation before writing anything.
- **`auto`** — batch, process every inbox file without per-file discussion.

`inbox/` is the only source of new content; `archive/` is immutable. Every ingest updates the right sub-index and appends to `wiki/log.md`.

---

## Mode selection

| User says | Mode |
|-----------|------|
| `next`, `what's next`, `start processing`, `ingest` (no qualifier) | `next` mode |
| `auto`, `auto ingest`, `process all`, `process inbox`, `batch` | `auto` mode |

If ambiguous, default to `next` — safer, nothing is written without confirmation.

---

## `next` mode — interactive, one file

### Step 0 — Detect stuck state (only if the user says "resume" or "something went wrong last time")
Most sessions skip this. Run it only when the user signals a prior run was interrupted, or when Step 1 reveals zero inbox files but you were expecting some. Compare `wiki/log.md`'s last `ingest` entry against the filesystem:

- If the log's `File: archive/X.md` exists and `wiki/sources/{slug}.md` exists → last ingest completed, proceed normally.
- If the log entry is missing but an archive file appears to have no matching Source page → a previous ingest probably crashed between the move (Step 9) and log-append (Step 12). Ask the user: "It looks like `archive/X.md` was moved but not logged — want me to reconstruct the log entry from the Source page's frontmatter?" On yes, synthesize the entry from `wiki/sources/{slug}.md` frontmatter (`ingested`, `title`) and the obvious Updated/New pages by scanning `## Sources` lists.
- If you see a Source page but no corresponding archive file → very unusual; flag to the user.

Don't treat this as the default — skip to Step 1 unless you have specific reason to think something's off.

### Step 1 — Find the next file
List files in `inbox/`. If empty, report "Inbox is empty — nothing to process." and stop.

Pick the **oldest file by creation time** (not alphabetical). This preserves the order the user encountered the topic.

**Platform-aware ordering:**
- macOS: `stat -f "%B %N" inbox/* | sort -n` (birthtime)
- Linux ext4: birthtime may be unavailable; fall back to `ls -ltr inbox/` (mtime)
- Whichever method is used, it must match what the `queue` skill uses

If `inbox/` contains subfolders (shouldn't per design, but guard): ignore them, operate only on files at the top level of `inbox/`.

### Step 2 — Read the file
Read in full. Extract: title (from filename and content), takeaways, entities mentioned, concepts mentioned, publication date if present.

If the file has no obvious title: derive one from the filename slug, or ask the user.

### Step 2.5 — Check for archive collision
Before previewing, check whether `archive/{same-filename}` already exists (the file was processed in a prior session), and if so whether the content differs. Two cheap shell commands do the job:

```bash
# 1. Name collision?
test -f "archive/$(basename inbox/X.md)" && echo "collision" || echo "clear"

# 2. If collision, are they byte-identical?
cmp -s inbox/X.md archive/X.md && echo "identical" || echo "different"
```

`cmp -s` returns exit 0 if identical, 1 if different, 2 on error. It bails on the first differing byte — faster than `diff` for this check, and handles binary content too. Then route by result:

- **Byte-identical** → this is a duplicate re-drop. Do not re-ingest. Move `inbox/X.md` → `archive/X_duplicate_{YYYY-MM-DD}.md` (timestamp prevents collision with future duplicates), append a `skip` log entry with reason "duplicate of archive/X.md (already ingested)", and tell the user:
  ```
  ⚠️ `inbox/X.md` is byte-identical to `archive/X.md` (already ingested on YYYY-MM-DD as [[Source Page]]).
  Moved to archive/X_duplicate_YYYY-MM-DD.md and skipped. Say "next" to continue.
  ```
  Stop here; do not run Step 3+.

- **Different content** → this is a revised version of a previously-ingested source. Surface it in the preview (Step 3) with a `⚠️ Revised source` note. The ingest proceeds, but with these changes:
  - Source filename in `wiki/sources/` gets a `-v2` (or `-v3`, etc.) suffix: `2026-04-14_my-article-v2.md`.
  - The new Source page's body starts with a line: `> Revises [[earlier Source Page]] (archive/X.md, ingested YYYY-MM-DD).`
  - The earlier Source page gets a reciprocal note under its body: `> Revised by [[new Source Page]] (YYYY-MM-DD).`
  - The inbox file, once confirmed, moves to `archive/X_v2.md` (or `-v3`) to avoid overwriting the original archive file.
  - `archive/` immutability is preserved — the original archive file is untouched.

- **Archive file exists but empty or unreadable** → unusual state; flag to user before proceeding.

This check must happen before any wiki writes. Never overwrite a file in `archive/`.

### Step 3 — Present the preview
Output this structure. **Do not write any wiki files yet.**

```
─────────────────────────────────────────────
📄 Next: `inbox/filename.md`
Inbox: N files remaining after this

Key takeaways:
1. ...
2. ...
3. ...

Entities identified:  X (new), Y (existing [[Y]]), Z (new)
Concepts identified:  A (existing [[A]]), B (new)
Potential conflicts:  none | ⚠️ [[Existing Page]] claims X, this file claims Y
Page size notes:      all within limits
                     | [[Entity X]] at 920 words now, this adds ~150 — will split
                     | [[Concept Y]] at ~950 words, getting tight (no split yet)
─────────────────────────────────────────────
```

For entities/concepts, mark `(new)` vs `(existing [[Page]])` so the user sees at a glance what's being created. Compare against actual wiki state — list `wiki/entities/` and `wiki/concepts/` before deciding.

For conflicts, check existing pages actually referenced by the takeaways. For size notes, see `references/size-limits.md` — flag both "will split" (over limit after this ingest) and "getting tight" (≥80% of limit).

**If Step 2.5 flagged this as a revised source**, add a line to the preview above the takeaways:
```
⚠️ Revised source — `archive/X.md` already exists (ingested YYYY-MM-DD as [[Earlier Source]]).
   This will create [[New Source Page-v2]] and cross-link both versions.
   Inbox file will move to archive/X_v2.md.
```

### Step 4 — Wait
Do nothing until the user responds. Accept these as confirmation (case-insensitive): `ok`, `yes`, `yeah`, `yep`, `save`, `confirm`, `looks good`, `go`, `go ahead`, `do it`, `ship it`, `proceed`, or any clear affirmative.

- **Discuss** → answer questions, incorporate feedback, re-present the preview if the plan changes meaningfully. Still don't write files.
- **Skip** (`skip`, `pass`, `skip it`) → move the file to `archive/{stem}_skipped{ext}`, append a `skip` entry to `wiki/log.md` per `../_shared/log-format.md`, stop.

### Step 5 — Execute full ingest

**Order matters — do it exactly this way** to avoid creating dangling links mid-run. The rule is: create the targets of links before the pages that contain them.

1. **Plan the write set.** From the preview, you already know which entities and concepts will be created or updated, and which sources the Source page will cite. List them — this is the write plan. Resolve any name conflicts before touching files (e.g., if "Qwen3-32B" already exists, don't create "Qwen3-32b"; merge into the existing page).

2. **Create empty stubs for every new entity and concept** (parent pages only, not sub-pages — sub-pages only exist after splits in Step 5). Each stub has frontmatter per `references/entity-template.md` or `references/concept-template.md` plus a single body line: `# {Name}`. This guarantees that any cross-reference between new entity and new concept pages resolves immediately, regardless of the order you populate them in. Takes about two seconds; eliminates a whole class of dangling-link bugs.

3. **Populate entity pages** at `wiki/entities/{Name}.md`.
   - New pages: fill the stub using `references/entity-template.md` skeleton.
   - Existing pages: merge into existing sections, bump `updated` to today, add a link in `## Sources`, and increment `source_count` **only if this source is new to the page** (check the `## Sources` list before incrementing — if the source is already listed, a re-ingest didn't add new information and the count stays).

4. **Populate concept pages** at `wiki/concepts/{Name}.md`. Same rule — fill stubs for new, merge for existing, same `source_count` guard.

5. **Flag contradictions.** If new content contradicts an existing claim in either the page you just updated or another page, add a `⚠️` line under `## Unresolved / Conflicts` in both pages with cross-references and source citations. If the section doesn't yet exist on an existing page, insert it just before `## Sources`. Never overwrite silently.

6. **Check page sizes on entity/concept pages.** For any page you just touched in steps 3–4, estimate word count (see `references/size-limits.md`). Over limit → split now. This must happen **before** step 7 so the Source page's links point at final page names.
   - When a page with an active conflict marker splits: keep the `⚠️` block on the parent page (it's for visibility), move other detail sections to the sub-page.

7. **Create the Source page** in `wiki/sources/YYYY-MM-DD_{slug}.md`.
   - `YYYY-MM-DD` is the **ingested date** (today), not the publication date. The source's `date` field in frontmatter holds the publication date.
   - If a filename collision exists (rare — same-day same-slug), append `-2`, `-3`, etc.
   - Slug = lowercase-dash form of the title.
   - Use `references/source-template.md`. Fill frontmatter completely; `archived_path: archive/filename.md` points at where the file will land in Step 9.
   - Every `[[Entity]]` / `[[Concept]]` link in `## Related Pages` resolves now because steps 2–6 created/split those pages first.
   - Respect the 400-word limit. Sources compress, not split — see `size-limits.md`.

8. **Update `last_cited`** on every Source page for which this ingest newly added an inbound link. The Source page you just created in step 7 has `last_cited: today` from its own frontmatter — no separate bump needed. For pre-existing Source pages that got newly linked from an entity/concept page you updated in step 3/4, bump to today. See `../_shared/last-cited.md` for the full rule.

9. **Move the inbox file.** `inbox/filename.md` → `archive/filename.md`. Use a single move (`mv`-equivalent), not copy-then-delete. **Before moving, verify `archive/filename.md` does not already exist** (Step 2.5 should have caught this earlier; this is a defensive check). If it does:
   - For a revised source (Step 2.5 flagged it): destination is `archive/filename_v2.md` (or `-v3`, etc. — use the next available suffix).
   - Otherwise: stop and report the collision; do not overwrite `archive/` content.

10. **Update affected sub-indexes.**
    - New entity parent page → add row to `wiki/_index_entities.md`.
    - Updated entity parent page → bump the `Updated` column and `Sources` count on the existing row.
    - Same pattern for `wiki/_index_concepts.md`.
    - New source page → add row to the **Active** section of `wiki/_index_sources.md`.
    - Sub-pages never appear in sub-indexes — only parent pages.

11. **Update `wiki/index.md`** along two axes:
    - **Core Pages:** add a page only if it meets all of — new, `source_count ≥ 3` after this ingest, core topic for the wiki. Objective rule prevents churn. Never add a page you'd expect `lint` to remove.
    - **Header stamp:** bump the `Pages: N | Last updated: YYYY-MM-DD` line if the page count changed (new entity/concept/source/synthesis parent pages) or if you edited Core Pages this ingest. The page count is a sum of parent pages across `wiki/{entities,concepts,sources,synthesis}/` — exclude sub-pages (`{Name}_{topic}.md`).
    - Keep `index.md` under 50 lines.

12. **Append to `wiki/log.md`.** If the file doesn't exist, create it empty first, then append. Format per `../_shared/log-format.md`:
    ```markdown
    ## [YYYY-MM-DD] ingest | Source Title
    File: `archive/filename.md`
    Created: [[Source Page]]
    Updated: [[Entity A]], [[Concept B]]
    New: [[Concept C]] (first appearance)
    Note: Conflict with [[Old Page]] flagged with ⚠️
    ```
    Omit `New:` / `Note:` lines if nothing applies.

### Step 6 — Report
```
─────────────────────────────────────────────
✅ Saved. N files remaining in inbox.
Created:  [[Source Page]]
Updated:  [[Entity A]], [[Concept B]]
New:      [[Concept C]] (first appearance)
Split:    [[Entity X]] → [[Entity X]], [[Entity X_topic]]   (only if splits happened)
Archived: inbox/filename.md → archive/filename.md

Say "next" to continue.
─────────────────────────────────────────────
```

### Step 7 — Check cadence signals
After reporting, compute two counters from `wiki/log.md` per `../_shared/log-format.md` ("Ingests since X counting rule"). The counter sums per-file ingests: each `ingest` entry = 1, each `auto-ingest` entry = N (parse `Batch of N files`).

- **Overview staleness:** ingests since most recent `overview` entry (or since start of log if none). If ≥10, append: `💡 Overview is stale (N ingests since last rewrite). Consider: update overview`.
- **Lint cadence:** ingests since most recent `lint` entry. If ≥20, append: `💡 Recommended: run lint (N ingests since last health check)`.
- **No overview ever:** if there has never been an `overview` entry and total ingests ≥ 10, hint: `💡 No overview yet. Consider: update overview`.

These are hints, not actions. The user decides when to run.

---

## `auto` mode — batch

### Step 1 — Find files
List `inbox/` with the same ordering as `next` mode. If empty → report and stop.

### Step 2 — Confirm before starting
```
Found N files in inbox. Running auto ingest — no per-file review.
Proceed? (yes / no)
```

Accept the same affirmative phrases as `next` mode Step 4. Do not proceed without one.

### Step 3 — Process each file
For each file in order, run Step 2.5 (archive-collision check) then Step 5 substeps 1–12 from `next` mode — **no preview, no wait**, but otherwise identical including the per-file `ingest` log entry.

Collision handling in auto mode:
- Byte-identical duplicate → auto-resolve: move to `archive/X_duplicate_{date}.md`, append `skip` log entry, continue. Count in the summary as "Duplicates skipped: N".
- Revised source → auto-resolve: ingest with `-v2` suffix, cross-link both versions, move inbox file to `archive/X_v2.md`. Count in the summary as "Revised sources: N".

**Failure handling:** if a file fails mid-processing (parse error, malformed frontmatter, unresolvable name collision, etc.):
- Do not leave partial state. If Source page was created but entity updates didn't complete, roll back the partial wiki writes for that file (delete the partial Source page and any new entity/concept pages that were created solely for this file; leave updates to pre-existing pages in place with a note in the failure log).
- Move the inbox file to `archive/{stem}_failed{ext}` so it doesn't re-try next batch.
- Append a per-file `ingest | FAILED:` entry to `log.md` per `../_shared/log-format.md` with a one-line `Reason:`.
- Continue with the next file.

### Step 4 — Summary
```
─────────────────────────────────────────────
✅ Auto ingest complete.
Processed:             N files
Source pages created:  N
Entity pages updated:  N
Concept pages updated: N
Pages split:           N
Conflicts flagged:     N (list: ⚠️ [[Page A]] vs [[Page B]])
Duplicates skipped:    N (list: filename — already ingested as [[Page]])
Revised sources:       N (list: filename → [[Page-v2]] revises [[Page]])
Failures:              N (list: filename — reason)
─────────────────────────────────────────────
```

Append a **summary** entry to `wiki/log.md` before the per-file entries (per `../_shared/log-format.md`):
```markdown
## [YYYY-MM-DD] auto-ingest | Batch of N files
Files: archive/a.md, archive/b.md, ...
Totals: sources N | entities updated N | concepts updated N | splits N | conflicts N | failed N
```

(Per-file `ingest` entries were already written during Step 3.)

### Step 5 — Cadence check
Run the same check as `next` mode Step 7. The counter handles `auto-ingest` entries correctly — one batch of 15 counts as 15 ingests.

---

## Hard constraints

- **Never write wiki files in `next` mode before the user confirms.** Discussion does not equal confirmation.
- **Never modify files in `inbox/` or `archive/`.** Moving is fine; editing is not.
- **Create link targets before citing pages.** Entity and Concept pages are created/updated in steps 2–3 of ingest; the Source page that links them comes in step 6. No dangling links ever exist, even mid-run.
- **Always split pages that exceed limits before finishing.** See `references/size-limits.md`. Sources compress, not split.
- **`archived_path` points to the moved location** in `archive/`, not back to `inbox/`.
- **`last_cited` bumps only on new inbound links** — see `../_shared/last-cited.md`. Not transitive.
- **Sub-pages never appear in sub-indexes.** Only parents.
- **Every `[[Page Name]]` link must resolve** to an existing file at the moment the link is written.
- **Synthesis pages are not created by this skill.** Create them in `query` after user confirmation.

## Reference files

Templates are split by page type — load only what the current ingest needs.

- `references/page-templates.md` — index of all template files with a loadout guide
- `references/source-template.md` — Source page
- `references/entity-template.md` — Entity parent page
- `references/concept-template.md` — Concept parent page
- `references/sub-page-template.md` — Entity/concept split sub-pages
- `references/size-limits.md` — size limits, word-count estimation, split rules
- `../_shared/log-format.md` — canonical `wiki/log.md` format
- `../_shared/last-cited.md` — when and how to bump `last_cited`
- `../_shared/frontmatter.md` — canonical frontmatter fields for every page type
