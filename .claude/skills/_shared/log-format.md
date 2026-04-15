# Canonical Log Format

Single source of truth for how `wiki/log.md` is written and read. Every skill that touches the log uses this spec so reads and writes stay consistent.

If `wiki/log.md` doesn't exist yet (fresh wiki), create it with an empty body before appending the first entry. It is a normal markdown file — no header needed.

---

## Operation enum

These are the only valid operation names. Use them verbatim — never `ingested`, never `auto_ingest`, never conjugations.

| Operation | Written by | Meaning |
|-----------|-----------|---------|
| `ingest` | `process` (next mode) | One file ingested interactively |
| `auto-ingest` | `process` (auto mode) | Batch of N files ingested |
| `query` | `query` | A question was answered from the wiki |
| `lint` | `lint` | A health check was run |
| `overview` | `overview` | `wiki/overview.md` was rewritten |
| `skip` | `process` | A file was moved to `archive/` with `_skipped` suffix without ingest |

---

## Entry shape

Every entry starts with `## [YYYY-MM-DD] {operation} | {short title}`. Body lines are `Key: value` pairs. Blank line between entries.

### `ingest`
```markdown
## [YYYY-MM-DD] ingest | Source Title
File: `archive/filename.md`
Created: [[Source Page]]
Updated: [[Entity A]], [[Concept B]]
New: [[Concept C]] (first appearance)
Note: Conflict with [[Old Page]] flagged with ⚠️
```
Only include `New:` if something was new. Only include `Note:` if there's something to note.

### `auto-ingest`
Batch runs write one **summary** entry followed by per-file `ingest` entries. This preserves per-file detail (for auditing) while making it easy to count batches.

Summary entry (written first):
```markdown
## [YYYY-MM-DD] auto-ingest | Batch of N files
Files: archive/a.md, archive/b.md, ...
Totals: sources N | entities updated N | concepts updated N | splits N | conflicts N | failed N
```

Then one `## [YYYY-MM-DD] ingest | ...` entry per successfully processed file (same format as interactive ingest above).

For failed files, write:
```markdown
## [YYYY-MM-DD] ingest | FAILED: filename.md
File: `archive/filename_failed.md`
Reason: (short description)
```

### `query`
```markdown
## [YYYY-MM-DD] query | Short summary of the question
Read: [[Page A]], [[Page B]], [[Page C]]
Archived as: [[Synthesis Page]]
```
Omit `Archived as:` if no synthesis page was created.

### `lint`
```markdown
## [YYYY-MM-DD] lint
Pages checked: N
Issues found: N
Fixed: (list applied fixes) — omit line if none
Pending user action: (list) — omit line if none
Archive candidates: (list) — omit line if none
```
If lint produced a full report (see `lint/SKILL.md` Step 6), append the full report below the summary line as a fenced section:
```markdown
<details>
<summary>Full report</summary>

(the full report text)

</details>
```

### `overview`
```markdown
## [YYYY-MM-DD] overview | Rewritten
Page counts: entities N | concepts N | sources N | synthesis N
```

### `skip`
```markdown
## [YYYY-MM-DD] skip | filename.md
File: `archive/filename_skipped.md`
Reason: (short description if user gave one)
```

For archive-collision duplicates detected by `process` Step 2.5, use the same `skip` operation with a structured reason:
```markdown
## [YYYY-MM-DD] skip | filename.md (duplicate)
File: `archive/filename_duplicate_YYYY-MM-DD.md`
Reason: byte-identical to archive/filename.md, already ingested as [[Source Page]] on YYYY-MM-DD
```

For revised sources (different content, same filename), a regular `ingest` entry is written instead, with a `Revises:` line:
```markdown
## [YYYY-MM-DD] ingest | Revised title
File: `archive/filename_v2.md`
Revises: [[Earlier Source Page]]
Created: [[New Source Page-v2]]
Updated: [[Entity A]], [[Concept B]]
```

---

## How `queue` renders log entries

Recent-activity display collapses each entry to one line. Map operation names like this when rendering:

| Operation in log | Display as |
|-----------------|------------|
| `ingest` | `ingest: Title` |
| `auto-ingest` | `auto-ingest: N files` |
| `query` | `query: question summary` |
| `lint` | `lint: N issues` (from the `Issues found:` body line) |
| `overview` | `overview: rewritten` |
| `skip` | `skip: filename` |

Rendering reads each entry's `##` header plus one key body line. It does not modify the source of truth.

---

## How to read "last N entries"

"Last N entries" means the last N `## [...]` headers, not the last N lines. Entries span multiple lines; a line-based tail will chop them.

To find entries of a specific operation, match the literal `## [YYYY-MM-DD] {operation}` prefix. Be careful: `ingest` is a prefix of `auto-ingest`, so a naive `## [*] ingest` pattern would also match `## [*] auto-ingest`. Match the full operation name including the following space or `|`.

---

## "Ingests since X" counting rule

Used by `process` cadence hints and `lint` overview-staleness check.

**An "ingest" for counting purposes = one file actually ingested, not one log entry.**

To count ingests since date/entry X:
1. Walk entries after X.
2. For each `## [date] ingest | ...` entry, add 1.
3. For each `## [date] auto-ingest | Batch of N files` entry, add N (parse from the `Batch of N files` title or the `Totals:` line).
4. Ignore `query`, `lint`, `overview`, `skip`, `FAILED:` entries — they don't count as ingests.

This keeps the count accurate whether the user worked interactively or via batch.
