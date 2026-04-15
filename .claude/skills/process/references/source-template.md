# Source Page Template

**Location:** `wiki/sources/YYYY-MM-DD_{slug}.md`
**Size limit:** 400 words. Compress aggressively — details belong on entity/concept pages.

`YYYY-MM-DD` is the **ingested date** (today), not the publication date. Publication date lives in the `date` frontmatter field.

## Placeholder rule

Strip every placeholder before saving — see `page-templates.md` "Placeholder handling." HTML comments are guidance for you, not content. Example bullets and placeholder `[[links]]` must be replaced with real content or deleted. Never leave `[[Entity Page]]` / `[[Concept Page]]` literally in a saved file.

---

## Template

Copy the frontmatter (fill placeholders). For the body, use the **section skeleton** — create only the sections that apply and write real content directly. Don't copy the `# Title` placeholder or the example `[[Entity Page]]` bullets.

```yaml
---
type: source
title: "Page title in human form"
date: YYYY-MM-DD
ingested: YYYY-MM-DD
updated: YYYY-MM-DD
last_cited: YYYY-MM-DD
status: active
source_type: article
archived_path: archive/filename.md
url: https://...
author: ""
tags: []
---
```

Body sections (in order, skip any without content):

- `# {actual title}`
- 1–2 sentence lead paragraph
- `## Key Takeaways` with real bullets (3–5 typical)
- `## Key Data / Evidence` with real numbers/quotes (omit section if none)
- `## Limitations / Open Questions` with real caveats (omit section if none)
- `## Related Pages` with real `[[Page]]` links — only pages that actually exist. Omit section if no related pages.

---

## Frontmatter notes

- **`date`** — publication date of the original source, if known. If unknown, omit the field (don't write `null`).
- **`ingested`** — today's date. The date the file moved from `inbox/` to `archive/`.
- **`updated`** — today on creation; bump on any content edit. Don't bump for pure `last_cited` edits.
- **`last_cited`** — today on creation. Bumped later per `../../_shared/last-cited.md` (new inbound links or `query` citations only).
- **`status`** — `active` on creation. `lint` may flip it to `archived` after user confirmation.
- **`source_type`** — `article | paper | video | note | data`.
- **`archived_path`** — the file's new home in `archive/`, not its inbox path.
- **`url`** — omit the field entirely if no URL. Don't write `url: ""`.
- **`author`** — optional. Empty string if unknown or not applicable.
- **`tags`** — array, empty is fine (`tags: []`).

## Body notes

- **Filename slug** — lowercase-dash form of the title. Strip articles. Example: `2026-04-14_qwen3-benchmark.md`.
- **400-word limit is tight on purpose.** A source page summarizes; it doesn't duplicate. If you can't fit, push detail into the entity/concept pages.
- **`Related Pages`** — real links only. If you can't name the related pages yet (e.g., ingest creates zero entities/concepts), delete the section. An empty section with placeholder links is worse than no section.
