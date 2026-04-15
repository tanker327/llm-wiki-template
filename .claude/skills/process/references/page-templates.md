# Page Templates — Index

Templates are split by page type so you only load the one(s) relevant to the current ingest.

| Page type | Template file | When to use |
|-----------|--------------|-------------|
| Source | `source-template.md` | Every ingested file produces exactly one |
| Entity | `entity-template.md` | Creating an entity parent page (products, tools, models, datasets, people) |
| Concept | `concept-template.md` | Creating a concept parent page (techniques, theory, design patterns) |
| Sub-page (split) | `sub-page-template.md` | When a parent entity or concept exceeds its word limit |

Synthesis pages are created by the `query` skill, not this one — no template here.

## Typical loadout

- **New source, new entity:** `source-template.md` + `entity-template.md`
- **New source, only updates to existing entity/concept pages:** `source-template.md` (merge into existing pages' existing sections — no template needed)
- **Any ingest that pushes a page over limit:** also load `sub-page-template.md` + `size-limits.md`

## Placeholder handling (applies to every template)

Templates contain three kinds of placeholder text that must be replaced or removed before saving:

1. **HTML comments** (`<!-- like this -->`) — these are guidance for you. Delete them before saving. They'd render as visible text in some Markdown viewers.
2. **Example bullets** like `- ...`, `- Compare [[Other Entity]]: how they differ`, `- Source [[A]] claims X, source [[B]] claims Y. Unresolved.` — these are illustrative. Replace with real content, or delete the whole bullet if nothing applies.
3. **Placeholder link text** like `[[Entity Page]]`, `[[Source Page]]`, `[[Parent Name]]`, `[[A]]` — these are stand-ins. Replace with real page names that actually exist, or delete the line. **Never save a page with placeholder links still in it** — they would immediately register as dangling links per the wiki's hard rules.

When in doubt, delete the section entirely. An empty section is better than one full of placeholder links.

## Cross-cutting rules

- Sub-pages (`{Name}_{topic}.md`) are **never** listed in `_index_entities.md` or `_index_concepts.md`. Only parent pages appear in sub-indexes.
- Every `[[Page Name]]` link must resolve to a real file. Confirm the target exists or is being created in this same ingest before writing the link.
- `archived_path` in source frontmatter points to the file's new home in `archive/`, never back to `inbox/`.
- `last_cited` semantics: see `../../_shared/last-cited.md`. Bumped only on new inbound links, not on re-reads.
