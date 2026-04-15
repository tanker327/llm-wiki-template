# Canonical Frontmatter Reference

Single source of truth for every frontmatter field used across the wiki. Extends WIKI_DESIGN §6 with the fields the skill layer actually writes. Where this file and WIKI_DESIGN conflict, this file wins — the skills are the production path.

All frontmatter is **flat YAML** (top-level scalar keys). No nested objects. Arrays are fine (`tags: []`).

---

## Fields by page type

### Source (`wiki/sources/YYYY-MM-DD_{slug}.md`)

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `type` | yes | `source` | Literal string |
| `title` | yes | string | Human-form title, matches filename slug |
| `date` | optional | date | Original publication date; omit field entirely if unknown |
| `ingested` | yes | date | The day the file moved from `inbox/` to `archive/` |
| `updated` | yes | date | Last content edit. Bump on content changes only — not on `last_cited` updates |
| `last_cited` | yes | date | See `last-cited.md`. Initialized to `ingested` on creation |
| `status` | yes | `active | archived` | `lint` may flip to archived after user confirmation |
| `source_type` | yes | `article | paper | video | note | data` | |
| `archived_path` | yes | path | `archive/filename.md` — never points back to `inbox/` |
| `url` | optional | string | Omit field entirely if no URL. Don't write `url: ""` |
| `author` | optional | string | Extension beyond WIKI_DESIGN §6; widely used in practice. `""` if unknown |
| `tags` | yes | array | Empty `tags: []` is fine |
| `deprecated` | optional | `true` | Add when the source is obsolete; don't delete the page |

### Entity (`wiki/entities/{Name}.md` — parent)

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `type` | yes | `entity` | |
| `title` | yes | string | Matches filename stem, preserves capitalization: `Qwen3-32B` |
| `updated` | yes | date | Bump on every edit |
| `source_count` | yes | int | Distinct sources contributing to the page. Never double-count the same source |
| `tags` | yes | array | |
| `deprecated` | optional | `true` | See WIKI_DESIGN §9 — use instead of deletion |

### Entity sub-page (`wiki/entities/{Name}_{topic}.md`)

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `type` | yes | `entity` | Same type as parent |
| `title` | yes | string | `"Parent Name — Topic"` (em-dash); filename uses underscore |
| `parent` | yes | string | `"[[Parent Name]]"` — extension beyond WIKI_DESIGN §6; tracks split relationship |
| `updated` | yes | date | |
| `tags` | yes | array | |

No `source_count` on sub-pages — the parent holds the canonical count.

### Concept (`wiki/concepts/{Name}.md` — parent)

Same shape as Entity, with `type: concept`. Filename usually lowercase-dash: `quantization.md`, `retrieval-augmented-generation.md`.

### Concept sub-page (`wiki/concepts/{Name}_{topic}.md`)

Same shape as Entity sub-page, with `type: concept`.

### Synthesis (`wiki/synthesis/YYYY-MM-DD_{slug}.md`)

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `type` | yes | `synthesis` | |
| `title` | yes | string | |
| `created` | yes | date | Fixed on creation |
| `updated` | yes | date | Bump on every edit |
| `question` | yes | string | Original user question, lightly cleaned, kept in question form |
| `confidence` | yes | `high | medium | low` | Same vocabulary used during `query` in-conversation |
| `tags` | yes | array | |
| `deprecated` | optional | `true` | |

### Overview (`wiki/overview.md`)

Special file — not indexed by any sub-index, linked from `wiki/index.md`.

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `title` | yes | string | `"Wiki Overview"` |
| `updated` | yes | date | Rewrite date |
| `entities` | yes | int | Parent-page count in `wiki/entities/` |
| `concepts` | yes | int | Parent-page count in `wiki/concepts/` |
| `sources` | yes | int | File count in `wiki/sources/` |
| `synthesis` | yes | int | File count in `wiki/synthesis/` |

No `type` field — `overview` is not in the type enum. Same principle as `index.md` and `log.md`, which have no frontmatter at all.

### Index / sub-indexes / log

`wiki/index.md`, `wiki/_index_*.md`, `wiki/log.md` have no frontmatter — they're navigation/record files. The only metadata is the `Pages: N | Last updated: YYYY-MM-DD` header line in `index.md`.

---

## Extensions beyond WIKI_DESIGN §6

WIKI_DESIGN §6 lists the core frontmatter fields. The skill layer uses these additional fields; treat this file as authoritative.

| Field | Used on | Why not in WIKI_DESIGN §6 | Keep? |
|-------|---------|---------------------------|-------|
| `author` | source | Spec gap — sources generally have authors | Yes |
| `parent` | entity/concept sub-pages | Sub-page concept wasn't in original spec | Yes |
| `deprecated` | any page | Hard rule exists (no deletion) but field wasn't documented | Yes |
| `entities`, `concepts`, `sources`, `synthesis` (counts) | overview | Overview wasn't in original spec | Yes |

If WIKI_DESIGN is updated later to formalize these, this file stays as the skills' reference.

---

## Rules across all page types

- **`tags`** — always present. Empty array `tags: []` is fine. No controlled vocabulary enforced; use judgment.
- **`updated`** — bump whenever you edit page content. Pure `last_cited` frontmatter edits do NOT bump `updated`.
- **Date format** — `YYYY-MM-DD` everywhere. Never write timestamps or time zones.
- **Missing vs empty** — for optional string fields, prefer omitting the field over writing an empty string (`url: ""` is worse than no `url:` line). For required fields with no value, write a sensible default (`author: ""` if unknown on a source).
- **Never delete pages.** Use `deprecated: true` on the frontmatter instead. `lint` surfaces deprecated pages still in heavy use.
