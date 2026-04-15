# Lint Checklist

For each check: what to look for, severity, how to apply the fix. Work top-to-bottom; later checks can depend on earlier ones.

---

## Definitions used throughout

**"Inbound link"** — a `[[Page Name]]` reference from another *content* page. Not from:
- `_index_entities.md`, `_index_concepts.md`, `_index_sources.md`, `_index_synthesis.md` (sub-indexes reference every page they list — counting those would make orphan detection meaningless)
- `wiki/index.md` Core Pages
- `wiki/overview.md` narrative
- `wiki/log.md`

Content pages = files in `wiki/entities/`, `wiki/concepts/`, `wiki/sources/`, `wiki/synthesis/`.

**Special files** — `wiki/index.md`, `wiki/overview.md`, `wiki/log.md`, and `wiki/_index_*.md` are special files. They are **never** checked for orphan status themselves; they always exist and are navigational infrastructure, not content. Do not flag them as orphans even if no content page links to them.

**Link syntax variants** — Obsidian supports aliased, header-anchored, and block-ref links. All count as real links:
- `[[Page Name]]`
- `[[Page Name|display text]]`
- `[[Page Name#Section]]`
- `[[Page Name^block-id]]`

When checking for links to a specific page, match the `Page Name` portion at the start of any `[[...]]` form. Regex: `\[\[Page Name(\||#|\^|\]\])`.

**"Ingests since X"** — per `../../_shared/log-format.md`: an `ingest` entry = 1, an `auto-ingest | Batch of N files` entry = N. Don't count log entries; count files.

---

## Page health

### Orphan pages — pages with no inbound `[[links]]` from content pages
**Severity:** Fix now (usually).
**How to find:** For each content page, grep the other content pages for any `[[Page Name]]` variant (see Link syntax variants above). Exclude sub-indexes, index.md, overview.md, log.md from the grep scope. Zero matches from content pages = orphan.
**Skip pages with `deprecated: true`** — they're intentionally out of the main graph.
**Sources count too** — a source with no inbound link from an entity or concept page is still an orphan.
**How to fix:**
- If the orphan is clearly related to existing pages, add `[[Orphan]]` links from relevant `Related Pages` / `Sources` / `Related Concepts` sections of those pages.
- If it's truly standalone, flag for user — maybe mark `deprecated: true`, or fill in related links.
- Don't delete. Hard rules forbid deletion; use `deprecated: true` instead.

### Oversized pages — word count over type limit
**Severity:** Real problem (indicates `process` failed to split during ingest — worth investigating).
**Limits:** Source 400, Entity 1000, Concept 1200. Synthesis has no hard limit.
**How to find:** `wc -w` on each file; subtract ~30 for frontmatter/headings. Above limit = needs action.
**How to fix:** Propose a split *before* executing. Identify cohesive detail sections that can move to `{Name}_{topic}.md` sub-pages (good candidates: Benchmarks, Changelog, Implementations). Bad candidates: Overview, Relationships, Sources, `⚠️ Unresolved / Conflicts` (conflicts stay on the parent for visibility). Show the user:
```
[[Entity X]] is ~1180 words. Proposed split:
  → [[Entity X_benchmarks]]: Performance / Metrics (~400 words)
  → [[Entity X_changelog]]: Version history (~200 words)
  [[Entity X]] remaining: Overview, Relationships, Limitations (~580 words)
```
Also mention: "This should have been caught during ingest — the last ingest that touched [[Entity X]] (see `log.md`) missed the split."

On yes, execute: create sub-pages, trim parent, add `> 📎 See also:` line, keep sub-pages out of sub-indexes. Sources compress instead of splitting.

### Contradictions — claims in one page that conflict with another
**Severity:** Fix now (add markers) + flag for user (resolve truth).
**How to find:** While reading pages during lint, watch for factual claims that contradict across pages — dates, numbers, capabilities, versioning.
**How to fix:** Add a `⚠️` line to the `## Unresolved / Conflicts` section of both pages with cross-references and source citations. If the section doesn't exist on a page yet, insert it just before `## Sources`. Resolving the actual truth requires user input or new sources.

### Missing concept pages — concepts mentioned in 2+ pages but no dedicated page
**Severity:** Suggestion.
**How to find:** Look for these signals across entity and concept pages:
- Terms in backticks that recur (technical terminology)
- Bullets under `## Relationships` naming a concept with no `[[link]]`
- Repeated unlinked noun phrases in domain-specific form
No fully deterministic rule — this check has inherent judgment. When in doubt, prefer false negatives over false positives (better to miss a candidate than suggest noise).
**How to fix:** List to the user: "These appear in 2+ pages with no dedicated concept page: X (in [[A]], [[B]]), Y (in [[B]], [[C]], [[D]])." Let the user pick which to create.

### Inaccurate `source_count` — frontmatter out of sync with `## Sources`
**Severity:** Fix now.
**How to find:** For every entity and concept page, count distinct `[[Source]]` links in the `## Sources` section. Deduplicate by page name — two bullets citing the same source count as one. Compare to frontmatter `source_count`.
**How to fix:** Set `source_count` to the actual count. Bump `updated` to today since you're touching frontmatter.

### `last_cited` drift — sources cited recently but with stale `last_cited`
**Severity:** Fix now (cheap; used by archiving).
**How to find:** For each entity/concept page updated in the last 30 days (frontmatter `updated`), read its `## Sources` section. For every `[[Source]]` link, check the Source page's `last_cited`. If the entity was updated 2026-04-10 but a cited source's `last_cited` is 2026-01-05, the `process` or `query` that updated the entity forgot to bump `last_cited`.
**How to fix:** Set the source's `last_cited` to the entity/concept's `updated` date (the closest-in-time citation event). Don't bump `updated` on the source — see `../../_shared/last-cited.md`. Note this in the lint report: "Bumped `last_cited` on [[Source]] to match [[Entity]]'s recent update."
**Skip if:** the entity's recent update didn't add a new link to that source (i.e., the source was already cited before the update). Transitive bumps are forbidden per the canonical rule.

### Deprecated pages still prominently linked
**Severity:** Fix now.
**How to find:** For any page with `deprecated: true`, check:
- Does it appear in `wiki/index.md` Core Pages? If yes → remove.
- Is it linked from 3+ non-deprecated content pages? If yes → surface to user as "replacement didn't take" signal.
**How to fix:** Remove from Core Pages. For heavy inbound links, ask the user: "Migrate these links to a replacement page, or un-deprecate?" Don't rewrite links unilaterally.

### Duplicate pages — two pages covering the same topic
**Severity:** Needs user decision (never merge unilaterally).
**How to find:** Look for:
- Similar titles (case/punctuation variants: `Qwen3-32B` vs `Qwen-3-32B` vs `qwen3-32b`)
- Same cited sources AND substantial overlap in `## Relationships` bullets
- Same type (don't flag an entity vs concept with similar names)
When flagging, show the user the diff — what each page has that the other doesn't — so they can decide which is canonical.
**How to fix:** Present: "Possible duplicates: [[Name A]] vs [[Name B]]. [[A]] uniquely has: ... [[B]] uniquely has: ... Which is canonical?" Wait for the user.

---

## Index health

### Sub-indexes missing entries
**Severity:** Fix now.
**How to find:** For each sub-index, compare rows against actual files:
- `_index_entities.md` rows vs parent files in `wiki/entities/` — sub-pages like `Name_topic.md` should NOT appear
- `_index_concepts.md` rows vs parent files in `wiki/concepts/` — sub-pages excluded
- `_index_sources.md` Active + Archived rows vs files in `wiki/sources/`
- `_index_synthesis.md` rows vs files in `wiki/synthesis/`
**How to fix:** Add missing rows with the correct schema per WIKI_DESIGN §4.1. Pull `title`, `updated`, `source_count` from frontmatter. Keep sorting consistent with existing rows.

### `wiki/index.md` Core Pages stale
**Severity:** Fix now.
**How to find:**
- Any Core Pages link that no longer resolves → stale, remove.
- Any page with `deprecated: true` still in Core Pages → stale, remove.
- Any page with `source_count ≥ 5` absent from Core Pages → candidate to add (suggest, don't force).
- If Core Pages exceeds ~10 entries OR `wiki/index.md` exceeds 50 lines → prune. Pruning removes the lowest-value entries until both limits hold:
  1. Sort current Core Pages by `source_count` ascending (lowest first).
  2. Remove the lowest until `wiki/index.md` fits under 50 lines AND Core Pages has ≤10 entries.
  3. For ties at the same `source_count`, prefer removing entities over concepts (concepts tend to have broader navigational value).
  4. Never remove a page that's the only entry under its theme — check the overview's themes for coverage.
**How to fix:** Apply the procedure above; report removals and additions to the user before saving. Bump `wiki/index.md`'s `Pages: N | Last updated:` header when changes land.

### Dangling links
**Severity:** Fix now.
**How to find:** Grep every `[[...]]` across content pages. Strip alias/header/block-ref suffixes to get the bare page name. Check that a page with that title exists (title matches filename stem for most pages; use frontmatter `title` as the canonical form).
**How to fix:** Report each dangling link with its source page. Then:
- If it's a rename (similarly-named file exists), update the link.
- If the target was never created, create the page (if the reference is legitimate and belongs in the wiki) or remove the link (if the reference was premature).
Never leave a dangling link — hard rule.

### `wiki/overview.md` stale
**Severity:** Suggestion (lint flags; `overview` skill rewrites).
**How to find:** Count ingests since the most recent `overview` entry in `log.md` per "Ingests since X" definition above. Stale at ≥10. If no `overview` entry ever AND total ingests ≥10, also stale.
**How to fix:** Suggest: "Overview is stale (N ingests since last rewrite). Run `update overview`?" Don't rewrite inside lint.

---

## Source archiving candidates

**Criteria:** `status: active` AND `ingested` ≥ 90 days ago AND `last_cited` ≥ 60 days ago.

**Missing `last_cited` handling:** If `last_cited` is absent or null in frontmatter, treat it as equal to `ingested`. A source that was ingested and never cited is eligible once `ingested` clears 90 days.

**Today's date:** use the environment context. Print it in the report header so the user can verify.

**Present to user:**
```
Archive candidates (today: 2026-04-14):
  - [[Source A]] — ingested 2025-11-02, last_cited 2025-12-10
  - [[Source B]] — ingested 2025-10-20, last_cited never (→ treated as 2025-10-20)
  - [[Source C]] — ingested 2025-09-15, last_cited 2025-10-01

Archive which of these? Answer with titles, "all", "none", or selective:
  e.g., "A and C but not B"
```

Parse partial selections carefully — accept "all", "none", specific titles, or exclusions. Confirm back: "Archiving [[A]], [[C]]. Leaving [[B]] active." before acting.

**Archiving procedure (per confirmed source):**
1. Set `status: archived` in frontmatter. Bump `updated` to today.
2. Compress the body to a **3-sentence summary** at the top: what the source was, what mattered, why notable.
3. Move the original content into a collapsed `## Archive` block:
   ```markdown
   ## Archive
   <details>
   <summary>Original content</summary>

   (original Key Takeaways, Evidence, Limitations, Related Pages)

   </details>
   ```
4. **Move the row in `_index_sources.md`.** Schema changes between tables — don't copy-paste:
   - **Active table schema:** `| Page | Type | Ingested |`
   - **Archived table schema:** `| Page | Ingested | Summary |`
   - Delete the row from Active. Add a row to Archived with `Page` = `[[Source Name]]`, `Ingested` = the ingested date, `Summary` = the first sentence of the new 3-sentence summary.
   - Sort the Archived table by `Ingested` descending (newest archived first).
5. Don't delete the page. Don't modify `archive/filename.md` (the original raw file).

---

## Non-blocking suggestions

Keep short and optional. Skip if nothing stands out.

- **Undeveloped references:** terms appearing in 3+ pages without their own page.
- **Re-read candidates:** older sources whose topic has been revisited by newer sources.
- **Coverage gaps:** topics referenced by core entities/concepts that have no inbound content.

Suggestions are never auto-acted on.

---

## Idempotency note

Some fixes can change what later checks see (adding an index entry changes orphan status of the indexed page; fixing a dangling link can create or remove one). After applying Fix-now items, re-run the affected checks once to verify nothing new surfaced. Don't loop forever — one re-run is enough; anything still broken means a user decision is needed.
