---
name: query
description: Answers questions using the wiki as the knowledge base via 3-hop index navigation, synthesizes answers with `[[Page]]` citations, and offers to preserve valuable answers as Synthesis pages. Use this skill whenever the user asks a substantive question that the wiki might answer — "what do you know about X", "what is", "compare X and Y", "which is better", "summarize", "explain", "what's the difference", "how does X relate to Y", "what have I read about" — or any question about a topic the wiki covers. Do NOT use for general-knowledge questions clearly outside the wiki's scope (if unsure after reading `wiki/index.md` Core Pages and the overview, fall back to general knowledge rather than pretending the wiki has no coverage).
---

# Wiki Query

Answer the user's question using the wiki. Navigate the layered index, cite the pages you draw on, and offer to preserve high-value answers as Synthesis pages.

The central constraint: **never load the full wiki**. Use 3-hop navigation.

---

## 3-hop navigation

```
1. Read wiki/index.md          → decide which sub-index(es) are relevant
2. Read the sub-index(es)      → identify target page names
3. Read target pages           → synthesize the answer
```

**Hop 1 — `wiki/index.md`** tells you which sub-index(es) to open. For broad topic-level questions ("what does this wiki cover?", "summarize the topic"), also open `wiki/overview.md` if it exists — it's the pre-synthesized answer for topic-level questions.

**Hop 2 — the sub-index** gives a one-line description of each page. Pick the ones that actually look relevant; don't grab every vaguely-related page. For comparison questions, you'll typically open two sub-indexes (both entities being compared).

**Hop 3 — the target pages** have the content. Read them in full and synthesize.

**Load more only if needed.** If the target pages refer to a page you didn't pull (e.g., a central `Related Concept` link), load that too. Don't pre-fetch "just in case."

### When `wiki/overview.md` doesn't exist
For broad questions, fall back to: read `wiki/index.md` Core Pages (if populated) plus the top 3–5 entries from each sub-index, then synthesize. At the end of the answer, mention: "No overview page exists yet. Run `update overview` to generate one."

### When the wiki has nothing relevant
Say so clearly — don't fabricate. To suggest what the wiki *does* cover:
- If `wiki/overview.md` exists, quote its "What's in here" themes.
- Otherwise read only `wiki/index.md` (never load all sub-indexes for the "not found" case) and list Core Pages + sub-index names.
- Then offer: "Want me to fall back to general knowledge, or search more broadly with a different phrasing?"

### Search-style queries ("find everything mentioning X")
The 3-hop pattern doesn't work for full-text search. For these, load the four sub-indexes and grep page names/summaries first; if that yields nothing, grep page bodies as a fallback. Grepping bodies is allowed here because 3-hop genuinely can't answer the question — but only for search-style queries, not normal Q&A.

---

## Answering

1. **Write the answer in natural language.** Full sentences, not bullets unless the question is list-shaped. Proportional to the question.

2. **Cite with `[[Page]]` links inline.** Citations point to specific pages.
   > [[Qwen3-32B]] scores higher than [[Llama-3-70B]] on MMLU by about 3 points, per [[2026-02-10_qwen-benchmarks]].

3. **Note confidence if partial or uncertain.** Use the enum vocabulary that synthesis pages use — `high`, `medium`, `low` — so the in-conversation framing matches what ends up in frontmatter if archived.
   > *Confidence: medium.* Only two sources cover this and they disagree on latency numbers (⚠️ flagged in [[Page]]).

4. **Never assert wiki-scoped facts without a citation.** If bringing in outside knowledge, mark it clearly: "The wiki doesn't cover this directly, but from general knowledge..."

---

## Update `last_cited`

Per `../_shared/last-cited.md`: bump `last_cited: today` on every Source page that appears as a `[[Source]]` link in your final answer text. Reading a source without citing it doesn't count.

- Update the frontmatter in place — don't rewrite the whole page.
- Don't bump `updated` for `last_cited`-only edits.
- Transitive citations don't count — if you cite entity A and A cites source S, don't bump S unless S appears in your answer text directly.

---

## Offer to archive as Synthesis

Preserve answers that would be costly to re-derive.

**Offer when all of:**
- The answer synthesized 2+ pages.
- The answer required multi-step reasoning across those pages (a comparison, tradeoff analysis, conclusion), not a one-shot lookup of two facts.
- The question is likely to recur — it's a framing or decision, not a moment-specific detail.

**Don't offer when:**
- The answer was a simple lookup.
- The question is narrowly time-bound ("what did I ingest yesterday").
- A synthesis page on this question already exists — but see "Updating an existing synthesis" below.

**Ask:**
> Worth saving this as a Synthesis page? (yes / no)

**On yes:**
1. Create `wiki/synthesis/YYYY-MM-DD_{slug}.md` using `references/synthesis-template.md`.
2. Fill `question` with the user's original phrasing, lightly cleaned.
3. Set `confidence` using the same vocabulary as in-answer: `high | medium | low`.
4. Add a row to `wiki/_index_synthesis.md` with columns `| Page | Question | Confidence | Created |` per WIKI_DESIGN §4.1.
5. If filename collides (same day, same slug): append `-2`, `-3`, etc.
6. If the synthesis answers a core question for this wiki, `lint` will decide later whether to add it to Core Pages — don't add unilaterally here.
7. Append a `query` entry to `wiki/log.md` per `../_shared/log-format.md`, including the `Archived as:` line.

**On no:** don't create the synthesis page, but still log the query (see Logging below).

### Updating an existing synthesis
If a synthesis page already answers this question and the new reading changes the answer:
1. Tell the user: "There's already a synthesis page [[existing]] for this question. Want to update it based on what we just went through?"
2. On yes: bump `updated` to today, adjust `confidence` if it shifted, append new evidence bullets, note the change in Counterpoints / Limits. Don't rewrite untouched sections.
3. On no: leave the existing page alone and just log the query.

---

## Logging

Every query — archived or not, hit or miss — gets a log entry per `../_shared/log-format.md`:

```markdown
## [YYYY-MM-DD] query | Short summary of the question
Read: [[Page A]], [[Page B]], [[Page C]]
Archived as: [[Synthesis Page]]
```

Omit `Archived as:` if nothing was archived. If `wiki/log.md` doesn't exist, create it empty first.

---

## Hard constraints

- **Navigate via the index** for normal Q&A. Grep/full-scan only for explicit search-style queries.
- **Never create a Synthesis page without user confirmation.**
- **Cite specific `[[Pages]]`**, not vague "according to the wiki."
- **`last_cited` bumps follow `../_shared/last-cited.md`** — only on Source pages that appear in the answer text. `overview.md`, entity pages, and concept pages don't have `last_cited` and aren't bumped.
- **If no relevant pages found, say so** — don't invent. Offer to fall back to general knowledge or rephrase.
- **Use the `high | medium | low` confidence vocabulary** in both conversational answers and synthesis frontmatter. Consistency matters when the answer becomes a page.
- **Read indexes and pages fresh every turn.** A previous session's ingest may have added pages; don't trust memory from earlier in the conversation or across sessions. Re-read `wiki/index.md` at the start of every query.

## References

- `references/synthesis-template.md` — canonical Synthesis page template.
- `../_shared/log-format.md` — canonical `wiki/log.md` format.
- `../_shared/last-cited.md` — when to bump `last_cited`.
- `../_shared/frontmatter.md` — canonical frontmatter fields for every page type.
