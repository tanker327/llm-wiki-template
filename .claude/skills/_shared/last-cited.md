# Canonical `last_cited` Rule

Single source of truth for when the `last_cited` frontmatter field on a Source page gets bumped. Multiple skills touch this field; without one rule, archiving decisions drift.

---

## Definition

`last_cited` = the date this source was most recently **used** by the wiki.

"Used" means exactly one of:

1. A wiki page was **created** that contains a `[[Source]]` link to it.
2. A wiki page was **updated** in a way that **adds a new `[[Source]]` link** to it (not merely re-saved with existing links).
3. `query` **directly cited** the source in an answer (the `[[Source]]` appeared in the generated response).

It is NOT bumped by:

- Re-saving a page that already linked to the source (no new link added).
- Reading a page that links to it, without generating an answer that cites it.
- Transitive references — if you update Entity A which already cites Source S, do not bump S unless your update added a new link to S somewhere.
- Linting, scanning, or overview rewrites that merely mention the source in prose or summary.

---

## Why this rule

The archiving rule (`lint`: `status=active + ingested 90+ days + last_cited 60+ days`) asks "is this source still being drawn on?" A bump means "something new in the wiki touched this source." A no-op means "the wiki moved on without it."

Transitive bumps would defeat the rule — every page update would cascade-bump all its sources, and nothing would ever archive.

---

## Operational guidance

**During `process` ingest** (per-operation):
- For every new source link you add to any page during this ingest, bump that source's `last_cited` to today.
- The source page you just created already has `last_cited: today` from its own frontmatter — no separate bump needed.

**During `query` answering**:
- After composing your answer, look at which `[[Source]]` links appear in the final answer text. For each such source, set `last_cited: today`.
- Reading a source to decide whether to cite it doesn't count. Only citations that survive into the answer count.

**During `lint`**:
- Never bump. Lint is read-only for `last_cited` — it uses the value to decide archiving candidates.

**During `overview`**:
- Never bump. Overview is a synthesis layer, not a citation event.

---

## Implementation

Edit the frontmatter in place — don't rewrite the full page just to bump one field. Bump `updated` only if you also changed page content; `last_cited` changes alone don't constitute a content edit.

If `last_cited` is missing on a source page (shouldn't happen, but can for hand-edited pages), treat it as the source's `ingested` date when evaluating archiving. When writing, always set it to today's date.
