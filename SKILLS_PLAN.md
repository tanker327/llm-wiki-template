# Wiki Skills Plan

> This document is the input spec for generating wiki skills using the skill-creator.
> For each skill: create it at `.claude/skills/{name}/SKILL.md` with the bundled
> resources described below.
> Reference files: `WIKI_DESIGN.md` for full spec, `CLAUDE.md` for command overview.

---

## Skill 1: `process`

### What it does
Handles ingesting files from `inbox/` into the wiki. Supports two modes:
- `next` — interactive, one file at a time, user confirms before anything is saved
- `auto` — batch, processes all inbox files sequentially without per-file discussion

### Trigger phrases
`next`, `auto`, `auto ingest`, `process all`, `process inbox`,
`ingest`, `start processing`, `what's next`

### Bundled resources

**`references/page-templates.md`**
Full markdown templates for all four wiki page types, ready to copy and fill:
- Source page (with all frontmatter fields)
- Entity page (with all sections)
- Concept page (with all sections)
- Synthesis page (with all sections)
- Entity sub-page (for splits)

**`references/size-limits.md`**
Quick reference card:
- Source: 400 words
- Entity: 1000 words
- Concept: 1200 words
- How to estimate word count
- Split decision rules and sub-page naming pattern

### Workflow the skill must implement

**`next` mode:**
1. List files in `inbox/` — if empty, report and stop
2. Pick the first file by **creation time, oldest first** — this preserves the
   chronological order in which you encountered the topic, building context
   progressively from foundations to recent developments
3. Read the file
4. Present structured preview (takeaways, entities, concepts, conflicts, size notes)
5. WAIT — do not write anything until user confirms
6. On confirm: run full ingest (create source page, update entities/concepts,
   flag conflicts, check sizes, split if needed, move file to `archive/`,
   update sub-indexes, append log entry)
7. Report what was saved, files remaining, prompt "say next to continue"

**`auto` mode:**
1. List files in `inbox/` — if empty, report and stop
2. Count and confirm with user before starting
3. Process each file ordered by creation time oldest first (same steps as next mode step 6, no preview)
4. Report summary (files processed, pages created/updated, conflicts, splits)

**Both modes — after each file:**
- Move `inbox/filename.md` → `archive/filename.md`
- Update `wiki/_index_entities.md`, `wiki/_index_concepts.md`,
  `wiki/_index_sources.md` as needed
- Update `wiki/index.md` Core Pages if a high-value page was created
- Append to `wiki/log.md`

### Key constraints
- Never write wiki files before user confirms (next mode)
- Never modify files in `inbox/` or `archive/`
- Always split pages that exceed size limits before finishing
- Set `archived_path` in Source page frontmatter to `archive/filename.md`
- Update `last_cited` on any Source pages referenced by updated pages

---

## Skill 2: `scan`

### What it does
Shows the current state of the inbox and wiki at a glance. Answers:
"what's pending?", "what have I processed?", "what's next?"

### Trigger phrases
`queue`, `status`, `what's in the inbox`, `what's pending`,
`how many files`, `show inbox`, `scan`

### Bundled resources
None needed — this skill is logic only, no templates.

### Workflow the skill must implement

1. List all files in `inbox/`
2. Count all files in `archive/`
3. Read `wiki/log.md` last 5 entries to surface recent activity
4. Report:

```
📋 Inbox Status
Pending:   N files

Next up:
1. inbox/filename-a.md
2. inbox/filename-b.md
3. inbox/filename-c.md
(+ N more)

Processed: M files (in archive/)

Recent activity:
- [date] ingested: Title A
- [date] ingested: Title B
```

5. If inbox is empty: "Inbox is empty — all files processed. M total in archive."

### Key constraints
- Read-only operation, never modifies anything
- Show max 5 "next up" files, summarize the rest as "(+ N more)"
- Always pull recent activity from log.md, not from memory

---

## Skill 3: `lint`

### What it does
Full health check of the wiki. Finds problems, suggests fixes, identifies
Source pages ready for archiving. Produces a lint report and appends it to log.md.

### Trigger phrases
`lint`, `health check`, `clean up`, `check the wiki`,
`find problems`, `wiki audit`

### Bundled resources

**`references/lint-checklist.md`**
Detailed checklist with exactly what to check and how to handle each issue:

*Page health checks:*
- Orphan pages: pages with no inbound `[[links]]` from other wiki pages
  → Fix: add links from related pages, or flag if truly standalone
- Oversized pages: estimate word count, flag any exceeding limits
  → Fix: propose split plan (which sections move to which sub-page)
- Contradictions: claims in one page that conflict with another
  → Fix: add `⚠️` marker to both pages with cross-reference
- Missing concept pages: concepts mentioned in 2+ pages with no dedicated page
  → Fix: list them, ask user which to create
- Duplicate pages: two pages covering the same topic
  → Fix: flag for user to decide on merge

*Index health checks:*
- Sub-indexes missing entries: compare `_index_*.md` tables vs actual files in
  `wiki/entities/`, `wiki/concepts/`, `wiki/sources/`, `wiki/synthesis/`
  → Fix: add missing rows to the relevant sub-index
- Dangling links: `[[Page Name]]` references where the file doesn't exist
  → Fix: list all dangling links with their source page
- `wiki/index.md` Core Pages stale: pages listed there that no longer exist,
  or new high-value pages not yet listed
  → Fix: update the Core Pages section

*Source archiving candidates:*
- Query: status=active + ingested date 90+ days ago + last_cited 60+ days ago
- Present the list to user
- Archive only the ones user explicitly confirms
- Archiving steps: set status=archived, compress body to 3-sentence summary,
  move original content to `## Archive` block, move row in `_index_sources.md`
  from Active to Archived section

*Suggestions (non-blocking):*
- Concepts or entities mentioned frequently but never developed
- Sources that might be worth re-reading given newer context
- New topics worth investigating based on gaps in coverage

### Workflow the skill must implement

1. Read `wiki/index.md` to get the full page inventory
2. Run all page health checks
3. Run all index health checks
4. Identify source archiving candidates (read frontmatter of all active sources)
5. Compile lint report:
   - Issues found (with severity: fix now / suggest / user decision needed)
   - Archive candidates list
   - Suggestions
6. Present report to user
7. For items the LLM can fix directly (missing index entries, adding links):
   ask user "Should I fix these now?"
8. For items requiring user decision (merges, archiving, new pages):
   list clearly and wait
9. Append full lint report to `wiki/log.md`:
   `## [date] lint`

### Key constraints
- Never archive a Source page without explicit user confirmation
- Never delete or merge pages unilaterally
- Fixes applied only after user says yes
- Always append the report to log.md even if no issues found

---

## Skill 4: `query`

### What it does
Answers questions using the wiki as the knowledge base. Navigates the layered
index to find relevant pages, synthesizes an answer with citations, and offers
to archive valuable answers as Synthesis pages.

### Trigger phrases
Any question directed at the wiki knowledge base:
`what do you know about`, `what is`, `compare`, `which is better`,
`summarize`, `explain`, `what's the difference`, `how does X relate to Y`,
`what have I read about`, `find`, `search`, or any open-ended question
that implies the answer should come from accumulated wiki knowledge.

### Bundled resources

**`references/synthesis-template.md`**
Full markdown template for Synthesis pages, ready to fill:
- Frontmatter (type, title, created, updated, question, confidence, tags)
- Sections: Conclusion, Reasoning, Evidence, Counterpoints/Limits, Related Pages

### Workflow the skill must implement

**Navigation (3-hop pattern — never load the full wiki):**
1. Read `wiki/index.md` → determine which sub-index(es) are relevant
2. Read the relevant sub-index(es) → identify target page names
3. Read target pages → synthesize answer
4. Load additional pages only if the answer genuinely requires them

**Answering:**
5. Synthesize answer in natural language with `[[Page]]` citations
6. Note confidence level if answer is partial or uncertain
7. Update `last_cited` in frontmatter of any Source pages directly used

**Archiving:**
8. If the answer required synthesizing 2+ pages AND has lasting reference value:
   → Ask: "Worth saving this as a Synthesis page?"
   → On yes: create `wiki/synthesis/YYYY-MM-DD_{slug}.md` using the template,
     add to `wiki/_index_synthesis.md`, append to `wiki/log.md`
   → On no: just continue

**Logging:**
9. Append to `wiki/log.md`:
   `## [date] query | Question summary`
   `Read: [[Page A]], [[Page B]]`
   `Archived as: [[Synthesis Page]]` (if applicable)

### Key constraints
- Always navigate via index — never load all wiki pages blindly
- Never create a Synthesis page without user confirmation
- If no relevant pages found: say so clearly, suggest what topics are covered,
  offer to search more broadly
- `last_cited` updates are lightweight — update frontmatter in place,
  no need to rewrite the full page
- Answers should cite specific `[[Pages]]`, not just assert facts from memory

---

## Notes for skill-creator

- All four skills should reference `WIKI_DESIGN.md` for the authoritative spec
  on page formats, frontmatter fields, naming conventions, and decision rules
- The `process` skill is the most complex — invest the most detail there,
  especially in `references/page-templates.md` so the LLM has exact templates
  to copy rather than reconstructing them from memory
- The `query` skill is the most frequently used — the 3-hop navigation pattern
  must be clearly specified so the LLM never loads the full wiki by default
- Skills should be self-contained: once a skill is loaded, the LLM should not
  need to read `CLAUDE.md` or `WIKI_DESIGN.md` to complete the task
- Keep each `SKILL.md` under 500 lines; overflow goes into `references/`
