# Entity Page Template (parent)

**Location:** `wiki/entities/{Name}.md`
**Size limit:** 1000 words. Split into `{Name}_{topic}.md` sub-pages when exceeded.

Entities are concrete things: people, companies, products, tools, models, frameworks, datasets. If it has a specific version or spec, it's an entity. Abstract ideas are concepts instead.

## Placeholder rule

See `page-templates.md` "Placeholder handling." Delete HTML comments before saving. Replace example bullets with real content or delete them. Never save with placeholder links like `[[Other Entity]]`, `[[Source Page]]`, `[[Concept Page]]` left in verbatim — they register as dangling links.

---

## Template

Copy the frontmatter (fill placeholders). For the body, use the **section skeleton** — create only the sections that apply and write real content directly. Don't copy the example bullets (`[[Other Entity]]`, `[[Source Page]]`, `Source [[A]] claims X`) verbatim.

```yaml
---
type: entity
title: "Entity Name"
updated: YYYY-MM-DD
source_count: 1
tags: []
---
```

Body sections (in order; omit any without content):

- `# {Entity Name}` (matches `title`)
- 1-line definition
- `> 📎 See also:` line — include ONLY if sub-pages exist
- `## Overview` — 2–4 paragraphs
- `## Key Capabilities / Features` — real bullets
- `## Performance / Metrics` — real metrics with source citations (omit if no data)
- `## Relationships` — real `[[links]]` only (omit if none)
- `## Known Limitations` — real bullets (omit if none)
- `## ⚠️ Unresolved / Conflicts` — only if flagged conflicts exist
- `## Sources` — real source links
- `## Related Concepts` — real concept links (omit if none)

---

## Frontmatter notes

- **`title`** — the entity's canonical name, matching the filename stem. Preserve capitalization and hyphens exactly: `Qwen3-32B.md` → `title: "Qwen3-32B"`.
- **`updated`** — today's date on any edit.
- **`source_count`** — number of distinct sources that have contributed. Increment once per source, not once per re-ingest of the same source.
- **`tags`** — array, empty is fine.
- **`deprecated: true`** — add this field (not in the template by default) when the page is obsolete instead of deleting it. See WIKI_DESIGN §9.

## Body notes

- **Filename** — canonical name preserving capitalization: `Qwen3-32B.md`, `RTX-5090.md`.
- **`> 📎 See also:`** line — include only if sub-pages exist. Omit the line entirely when there are none.
- **`## ⚠️ Unresolved / Conflicts`** — omit the section when there are no conflicts. Don't save with the example `Source [[A]] claims X` bullet left in.
- **Listed in `_index_entities.md`** — add or update the row on every create/update.
- **Sub-pages do NOT appear in `_index_entities.md`** — only parent pages.
