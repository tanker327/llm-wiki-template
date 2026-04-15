# Page Size Limits & Split Rules

Every wiki page has a soft word-count budget. Oversized pages get slow to load, hard to skim, and redundant with sub-pages — split them before finishing any ingest.

---

## Size check procedure

Run this after every ingest, on every page you just created or modified. Do NOT finish the ingest with an unresolved oversized page.

```
For each page you touched during this ingest:

  1. Look up its limit
       Source   → 400 words
       Entity   → 1000 words
       Concept  → 1200 words
       Synthesis → no hard limit (skip)

  2. Estimate word count (see "How to estimate" below)

  3. Decide:

       word_count < limit × 0.8   → OK, move on
       word_count ≥ limit × 0.8   → under but getting tight:
                                    note in your ingest report so the user
                                    knows a split is likely next time; no
                                    action this turn
       word_count ≥ limit         → must act this turn:
                                      • Source page  → compress, do not split
                                      • Entity page  → split into sub-pages
                                      • Concept page → split into sub-pages

  4. If action taken, record it in the ingest report & log.md entry:
       "Split: [[Entity X]] → [[Entity X]], [[Entity X_topic]]"
       "Compressed: [[Source Y]] (was ~520 words, now ~380)"
```

**Why check every touched page, not just new ones?** Updates to existing pages are the usual reason a page crosses its limit — a page that was fine last month may be over today after a few source additions.

**Why the 80% "getting tight" signal?** It's cheap to mention in the report and saves the next ingest from having to split mid-run. It's a heads-up for the user, not a required action.

---

## Size budget

| Page type | Word limit | Action when exceeded |
|-----------|-----------|---------------------|
| Source    | 400       | Compress body; push details to entity/concept pages |
| Entity    | 1000      | Split detail sections into `{Name}_{topic}.md` sub-pages |
| Concept   | 1200      | Split detail sections into `{Name}_{topic}.md` sub-pages |
| Synthesis | no hard limit | Stay focused on the original question |

---

## How to estimate word count quickly

Pick whichever is easier:

- **Line heuristic:** ~12 words per average prose line. 80 lines of body prose ≈ 960 words.
- **Visual cue:** if a page fills more than ~1.5 screens of scrolled text in a normal editor, it's almost certainly over 1000 words.
- **Count if borderline:** run `wc -w` on the file, subtract ~30 words for frontmatter and headings.

Don't try to be exact — the limit is a guardrail, not a contract. If you're confident a page is safely under, move on.

---

## When to split

Trigger a split when:
- Post-ingest word count exceeds the limit, **or**
- A single detail section is already large and you know the next ingest will push it over

Don't split:
- Pages near but under the limit — leave headroom for the next update
- Synthesis pages — they have no hard limit
- Sources — compress instead of splitting

---

## How to split

(Applies to Entity and Concept pages only. Sources compress — see section below.)

1. **Pick cohesive detail sections** to move out. Good candidates: `Performance / Metrics`, `Changelog`, `Benchmarks`, deep `Core Mechanism` details, long case studies.

   **Never split out:**
   - `Overview`, `Relationships`, `Sources` — core parent purpose
   - `⚠️ Unresolved / Conflicts` — must stay on the parent for visibility; conflicts are the last thing you want hidden inside a sub-page

2. **Create the sub-page** at `wiki/entities/{Name}_{topic}.md` or `wiki/concepts/{Name}_{topic}.md`. Use the sub-page template (see `page-templates.md`). Carry full context — the sub-page should be readable on its own.

3. **Trim the parent page:**
   - Remove the sections that moved.
   - Leave a 1-line pointer where each section used to be: `See [[Parent_topic]] for details.`
   - Add (or extend) the navigation line near the top of the parent:
     ```markdown
     > 📎 See also: [[Parent_topic1]] · [[Parent_topic2]]
     ```

4. **Do NOT add the sub-page to sub-indexes.** `_index_entities.md` and `_index_concepts.md` list only parent pages. Sub-pages are reached via the parent's `See also` line.

5. **Log the split** as part of the ingest log entry:
   ```
   Split: [[Entity X]] → [[Entity X]], [[Entity X_topic]]
   ```

---

## Sub-page naming

- Use underscore between parent name and topic: `Qwen3-32B_benchmarks.md`, not `Qwen3-32B-benchmarks.md` (dashes stay inside the name, underscores separate name from topic).
- Topic names are lowercase, short, descriptive: `benchmarks`, `changelog`, `integrations`, `limitations`, `history`.
- If a parent has multiple sub-pages, keep the naming parallel: `Qwen3-32B_benchmarks`, `Qwen3-32B_changelog` — not a mix of styles.

---

## Source pages: compress, don't split

Source pages summarize one ingested file. When a source is too long, the answer is always "compress" — details belong on entity/concept pages, where knowledge accumulates across multiple sources.

### How to compress

1. **Tighten takeaways.** Convert multi-sentence bullets into one clean sentence each. Aim for 3–5 takeaways max.
2. **Move data to entity/concept pages.** Specific benchmark numbers, quotes, capability claims — those go on the entity or concept page that the source informs. Leave a pointer: "See [[Entity X]] for specific benchmark numbers."
3. **Cut duplication.** Anything the entity/concept page already says doesn't need to be restated on the source page.
4. **Keep the essentials.** A source page must retain: what it is, when/who, the 3–5 takeaways, any limitations or open questions that would affect how we use the source later.

If you can't compress below 400 words without losing core meaning, that's a signal the source is really multiple sources bundled — split the **original file in `inbox/`** before ingest (user action, outside this skill), not the wiki page.

Log as: `Compressed: [[Source Y]] (was ~520 words, now ~380)`.
