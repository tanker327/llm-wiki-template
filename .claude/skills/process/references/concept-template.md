# Concept Page Template (parent)

**Location:** `wiki/concepts/{Name}.md`
**Size limit:** 1200 words. Split into `{Name}_{topic}.md` sub-pages when exceeded.

Concepts are abstract ideas: techniques, methodologies, theory, design patterns, terminology. If it takes more than a sentence to explain and has relationships with other entities/concepts, it's a concept.

## Placeholder rule

See `page-templates.md` "Placeholder handling." Strip HTML comments, replace or delete example bullets and placeholder `[[links]]` before saving. Never commit a page with `[[Broader Concept]]` or `[[Source Page]]` left literally in the text.

---

## Template

Copy the frontmatter (fill placeholders). For the body, use the **section skeleton** — create only the sections that apply and write real content directly. Don't copy the example `[[Broader Concept]]`, `[[Parallel Concept]]`, `[[Source Page]]` bullets verbatim.

```yaml
---
type: concept
title: "Concept Name"
updated: YYYY-MM-DD
source_count: 1
tags: []
---
```

Body sections (in order; omit any without content):

- `# {Concept Name}` (matches `title`)
- 1-line definition
- `> 📎 See also:` line — include ONLY if sub-pages exist
- `## Explanation` — plain-terms definition
- `## Core Mechanism` — how it works
- `## Variants / Subtypes` — real bullets (omit if none)
- `## When to Use vs When Not To` — real guidance (omit if none)
- `## Relationships` — real `[[links]]` to parent/child/related concepts (omit if none)
- `## Implementations / Examples` — real entity links (omit if none)
- `## ⚠️ Unresolved / Conflicts` — only if flagged conflicts exist
- `## Sources` — real source links

---

## Frontmatter notes

- **`title`** — match the filename stem. Concepts are usually lowercase-dash: `quantization.md` → `title: "quantization"`.
- **`updated`** — today's date on any edit.
- **`source_count`** — increment once per new source, not per re-ingest.
- **`deprecated: true`** — add when obsolete; don't delete pages. See WIKI_DESIGN §9.

## Body notes

- **Filename** — lowercase-dash form matching how the concept is normally written: `quantization.md`, `retrieval-augmented-generation.md`.
- **Decision rule for creating a concept page:** appears in 2+ sources OR takes more than a single sentence to define AND has clear relationships to other pages. Don't stub every term.
- **Listed in `_index_concepts.md`** — add or update the row on every create/update.
- **Sub-pages do NOT appear in `_index_concepts.md`** — only parent pages.
