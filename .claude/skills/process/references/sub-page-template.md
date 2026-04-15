# Entity/Concept Sub-Page Template (split)

**Location:** `wiki/entities/{Name}_{topic}.md` or `wiki/concepts/{Name}_{topic}.md`
**Purpose:** Holds detail sections split out of a parent page that exceeded its word limit.
**Not listed in sub-indexes.** Linked from the parent's "See also" line.

Used when a parent page exceeds its limit (Entity 1000 words, Concept 1200). See `size-limits.md` for when and how to split.

## Placeholder rule

Strip HTML comments before saving. Replace the `[[Parent Name]]` placeholder with the real parent page name. Never save with `[[Source Page]]` or `[[Parent Name]]` left literally.

---

## Template

Copy the frontmatter with the real parent name substituted in. For the body, write real section titles and real content — don't leave any `[[Parent Name]]` / `[[Source Page]]` placeholders verbatim.

```yaml
---
type: entity
title: "Real Parent — Topic"
parent: "[[Real Parent]]"
updated: YYYY-MM-DD
tags: []
---
```

Body:
- `# {Real Parent — Topic}` (matches `title`)
- `> ↩ Parent: [[Real Parent]]` (real parent link)
- The detail sections that moved out of the parent, with their original section headings and enough context to read on its own
- `## Sources` — the sources relevant to this sub-page's content (duplicate from parent where applicable)

---

## Frontmatter notes

- **`type`** — matches the parent: `entity` for entity sub-pages, `concept` for concept sub-pages.
- **`title`** — `"Parent Name — Topic"` using an em-dash. Filename uses underscore: `ParentName_topic.md`. Different separators on purpose — the title reads naturally, the filename is parseable.
- **`parent`** — the parent page name in `[[link]]` form. Non-standard field; used by the wiki to track the split relationship.
- **`updated`** — today's date on any edit.
- **`source_count`** is not tracked on sub-pages — the parent holds the canonical count.

## After creating a sub-page, update the parent

1. **Remove** the detail sections that moved to the sub-page.
2. **Leave a short pointer** where each section used to be: `See [[Parent_topic]] for details.`
3. **Add or extend** the navigation line near the top of the parent:
   ```markdown
   > 📎 See also: [[Parent_topic1]] · [[Parent_topic2]]
   ```
4. **Keep `⚠️ Unresolved / Conflicts` on the parent** — conflicts need parent-level visibility, so never move that section to a sub-page.

## Naming rules

- **Separator** — underscore between parent name and topic: `Qwen3-32B_benchmarks.md`, not `Qwen3-32B-benchmarks.md`. Dashes stay inside the name; the underscore marks the split.
- **Topic names** — short, lowercase, descriptive: `benchmarks`, `changelog`, `integrations`, `limitations`, `history`.
- **Parallel naming** — if a parent has multiple sub-pages, keep names parallel: `Qwen3-32B_benchmarks`, `Qwen3-32B_changelog`.
- **Self-contained** — a reader landing on the sub-page directly should understand what it's about. Include enough context; don't assume they came from the parent.
- **Sub-pages do NOT appear in `_index_entities.md` or `_index_concepts.md`.** Only parents.
