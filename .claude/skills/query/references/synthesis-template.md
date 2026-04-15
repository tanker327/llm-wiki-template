# Synthesis Page Template (canonical)

**Location:** `wiki/synthesis/YYYY-MM-DD_{slug}.md`
**Size:** No hard limit, but stay focused on the original question.

Synthesis pages are created by `query` (this skill), not by `process`. They preserve answers that would be costly to re-derive — comparisons, tradeoff analyses, reasoned conclusions.

## Placeholder rule

Strip HTML comments before saving. Replace example bullets and placeholder `[[links]]` with real content or delete the lines. Never save with `[[Source Page A]]` / `[[Entity Page]]` left literally.

---

## Template

Copy the frontmatter (fill placeholders with real values). For the body, write the four spine sections with real content — don't copy the example `[[Source Page A]]` / `[[Entity Page]]` bullets verbatim.

```yaml
---
type: synthesis
title: "Analysis Title"
created: YYYY-MM-DD
updated: YYYY-MM-DD
question: "The original question that triggered this page"
confidence: medium
tags: []
---
```

Body sections (in order — all four are required; never omit any):

- `# {Analysis Title}` (matches `title`)
- `## Conclusion` — lead with the answer, one short paragraph. Someone reading only this should get the core answer.
- `## Reasoning` — the argument connecting evidence to answer. Not a restatement of evidence; an explanation of why it points where it does.
- `## Evidence` — real `[[Source]]` / `[[Entity]]` / `[[Concept]]` bullets with the specific finding each contributes.
- `## Counterpoints / Limits` — where confidence drops, disagreements between sources, cases where the answer might not hold. Honest limits make the synthesis more useful.
- `## Related Pages` (optional) — real `[[links]]` to entities, concepts, or prior synthesis pages at the center of this analysis. Omit if nothing obvious.

---

## Frontmatter notes

- **`title`** — short, question-y or comparison-y: "RTX 5090 vs 4090 for inference", "Why Qwen3 beats Llama-3 on reasoning". Matches the filename slug in human form.
- **`created`** — today on creation.
- **`updated`** — today on creation; bump on any edit.
- **`question`** — the user's original phrasing, lightly cleaned. Keep question form so future queries can match.
- **`confidence`** — one of exactly `high | medium | low`. Use this same vocabulary when expressing confidence in-conversation during `query` answers, so the framing is consistent when the answer becomes a page.
  - `high` = multiple independent sources, no contradictions, clear answer
  - `medium` = reasonable support with minor gaps
  - `low` = speculative, single source, or significant unresolved conflict
- **`tags`** — empty is fine.

## Filename notes

- **Slug** — lowercase-dash form of the title. Strip articles. Example: `2026-04-14_rtx5090-vs-4090.md`.
- **Collisions** — if two syntheses on the same day produce the same slug, append `-2`, `-3`, etc.: `2026-04-14_rtx5090-vs-4090-2.md`.

## Structure notes

- The four body sections (Conclusion / Reasoning / Evidence / Counterpoints) are the spine. Consistent structure makes synthesis pages skimmable across the wiki.
- **Related Pages** links the entities and concepts at the center of the analysis, not every page mentioned. Evidence already lists sources.
- **Updating later:** if a new source changes the answer, bump `updated`, adjust `confidence` if it shifted, add evidence bullets, note the change in Counterpoints. Don't rewrite untouched sections.

## Registration

After saving, add a row to `wiki/_index_synthesis.md` per WIKI_DESIGN §4.1:

```markdown
| Page | Question | Confidence | Created |
|------|---------|------------|---------|
| [[Analysis Title]] | The question | medium | 2026-04-14 |
```
