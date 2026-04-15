---
name: queue
description: Shows the current state of the wiki inbox and archive at a glance — what's pending, what's been processed, recent activity. Use this skill whenever the user asks "what's in the inbox", "what's pending", "how many files", "queue", "status", "show inbox", "scan", "what's left", "anything to ingest", or "show me the queue". Read-only — never modifies anything. Use this before the user decides whether to run `process`.
---

# Wiki Queue (inbox status)

Answer "what's the state of my wiki right now?" — inbox queue, archive count, recent activity. Read-only; do not modify any file.

The canonical command in `CLAUDE.md` is `queue`. `scan` is an alias.

---

## Workflow

### Step 1 — List inbox
List files in `inbox/`. Count them. Capture the first 5 filenames, ordered by creation time oldest first.

**Ordering method (platform-aware):**
- macOS: `ls -ltU inbox/` or `stat -f "%B %N" inbox/* | sort -n` (birthtime)
- Linux ext4: birthtime may be unavailable; fall back to mtime via `ls -ltr inbox/`
- The goal is "oldest first" — whichever timestamp is available as a stable creation signal on the current platform

Ordering must match what `process` uses, so both skills agree on "next up."

### Step 2 — Count archive
List `archive/`. Count three buckets separately by filename suffix:
- **Processed**: files without `_skipped` or `_failed` in the filename
- **Skipped**: files with `_skipped` suffix
- **Failed**: files with `_failed` suffix (from `auto` mode failures)

Report skipped/failed only if non-zero — most wikis will have none.

### Step 3 — Read the last 5 log entries
Read `wiki/log.md`. Extract the last 5 entries by counting `## [date] ...` headers, not by lines — entries span multiple lines; a line-based tail would chop them.

Render each per the display map in `../_shared/log-format.md`:

| Operation in log | Display line |
|-----------------|--------------|
| `ingest` | `ingest: Title` (from the `## ingest | Title` header) |
| `auto-ingest` | `auto-ingest: N files` (from `Batch of N files` in the header) |
| `query` | `query: question summary` |
| `lint` | `lint: N issues` (parse from `Issues found: N` body line) |
| `overview` | `overview: rewritten` |
| `skip` | `skip: filename` |

Match operation names exactly. Note that `ingest` is a prefix of `auto-ingest` — anchor the match to include the trailing space or `|`.

If `wiki/log.md` doesn't exist: omit the "Recent activity" section entirely and add a one-line hint: `No activity logged yet — run `next` to start ingesting.`

### Step 4 — Detect stale state and archive-collision candidates

**Stale state:** If inbox has files **and** the last 5 log entries contain zero `ingest` or `auto-ingest` entries, surface it:
```
⚠️ Inbox has N files but no recent ingests.
```
This prevents the user from forgetting the queue while running queries/lints.

**Archive-collision candidates:** For each inbox file, check whether `archive/{same-filename}` exists. One cheap shell pass finds all matches:

```bash
# List inbox filenames that also exist in archive/
for f in inbox/*.md; do
  name=$(basename "$f")
  [ -f "archive/$name" ] && echo "$name"
done
```

If any matches, list them as a warning:
```
⚠️ Archive collisions detected — these inbox filenames match existing archive files:
  - inbox/X.md ⇄ archive/X.md (process will check byte-equality and auto-resolve as duplicate or revised source)
  - inbox/Y.md ⇄ archive/Y.md
```
Don't read the content here; just list the name matches. `process` handles the byte-equality check (via `cmp -s`) and routing in its Step 2.5.

Both warnings appear above the recent-activity section when present.

### Step 5 — Report

**Non-empty inbox, normal state:**
```
📋 Inbox Status
Pending:   N files

Next up:
1. inbox/2026-04-01_article-a.md
2. inbox/2026-04-03_paper-b.md
3. inbox/2026-04-04_notes-c.md
4. inbox/2026-04-05_video-d.md
5. inbox/2026-04-05_article-e.md
(+ 3 more)                         ← only when pending > 5

Processed: M files (in archive/)
Skipped:   K files                 ← only if K > 0
Failed:    F files                 ← only if F > 0

Recent activity:
- [2026-04-10] ingest: Qwen3 benchmark results
- [2026-04-09] query: RTX 5090 vs 4090 for inference
- [2026-04-08] auto-ingest: 4 files
- [2026-04-05] lint: 3 issues
- [2026-04-01] overview: rewritten
```

**Empty inbox:**
```
📋 Inbox is empty — all files processed.
Processed: M files total (in archive/)
Skipped:   K files                 ← only if K > 0

Recent activity:
- [2026-04-10] ingest: ...
- ...
```

**Stale signal (if detected) appears above "Recent activity".**

---

## Hard constraints

- **Read-only.** Never write, move, or delete anything. `queue` itself is not a loggable operation — don't append to `log.md`.
- **Exactly 5 "next up" filenames max.** Show fewer if fewer pending. Show `(+ N more)` only when pending > 5.
- **Pull recent activity from `wiki/log.md`**, not from memory or prior conversation. Read fresh every time — after any session activity, indexes and logs may have changed.
- **Count skipped/failed separately from processed.** "Processed" = actually-ingested files only.
- **Entry count = `##` headers**, not lines. Multi-line entries must not be chopped.
- **Ordering matches `process`.** Both skills must use the same "oldest first by creation time" method.

## Reference

- `../_shared/log-format.md` — canonical log entry shapes and rendering map.
