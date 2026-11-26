---
name: document-navigator
description: Open one ike document and browse its metadata, table of contents and sections. Use when asked to open, explore or read a section of a specific ike document.
---

# Document Navigator

## Purpose

Interactively browse a single ike document — metadata, table of contents, and section-by-section reading — with a citation link attached to every display. Optimised for "walk me through this source" rather than corpus-wide search.

For corpus-wide discovery, use `corpus-search`. For sustained multi-source analysis, use `academic-review` or `article-writing`. For claim evaluation, use `source-verification`.

## Before Starting

Call `get_server_instructions` once per session. The server may return corpus-specific guidance on document handling that overrides the defaults below.

## Resolving the Document

The user may refer to a document in one of three ways. Handle each case before any content retrieval:

- **`short_id`** — alphanumeric, 8+ characters, no spaces (example: `a1b2c3d4e5f`). Use it directly as the document identifier.
- **Title fragment** — anything with spaces or capitalised title-case words. Call `search_documents` with the fragment as the query. A single hit: proceed with that document. Multiple hits: present them as a numbered list (title, authors, year, `short_id`) and ask the user to pick one. No hits: report that and suggest alternative phrasings or broader terms.
- **Nothing provided** — call `list_documents` and ask the user to pick from the result. Do not guess.

## Document Overview

Once the document is resolved, call `read_document` (`part="metadata"`) and display:

- Title, author(s), publication year
- Document type (article, book, chapter, report, etc.)
- Page count and chunk count
- Citation link: the `citation_link` of a passage you read

Keep this block compact — it is context for the TOC, not the main output.

## Table of Contents

Call `read_document` (`part="toc"`) and render the heading hierarchy as an indented numbered tree. Preserve the server's heading levels — a level-2 heading stays indented one level under its parent level-1. Number each top-level section for easy selection:

```
1. Introduction
2. Background
   2.1. Related Work
   2.2. Theoretical Framework
3. Methodology
```

If the document has no page index (legacy uploads, scanned documents without structure), say so and offer to read by chunk index or retrieve full content instead.

## Interactive Section Reading

Ask which section to read. When the user picks one:

1. Call `read_document` (`part="section"`) with the heading text as it appeared in the TOC (exact match).
2. If the heading lookup fails (slight mismatch, ambiguous heading), fall back to `read_document` (`part="passage"`) at the nearest chunk index implied by the TOC entry.
3. Display the section content followed by a citation link on its own line.
4. Do not interpret or summarise the section content unless the user asks — this skill is a reader, not a summariser.

After showing a section, offer:

- Read another section (re-display the TOC if needed)
- Get the full document content (`read_document` (`part="full"`))
- Return to the table of contents
- Search within this document for a specific term — call `search_documents` with `documents: [...]` scoped to just this document

## Summarize

When invoked to summarize (the workbench's `Summarize` chip, or a user asking to summarize
rather than browse), skip the interactive read-by-section flow above and instead complete the
section-by-section walk on the document's behalf: call `read_document` (`part="toc"`) for the TOC, then
`read_document` (`part="section"`) for every section in order, and produce a structured summary — one
paragraph per top-level section, following the TOC's own hierarchy — with a citation on every
paragraph. Distinguish what the document states from any synthesis across sections. When asked to
save the summary, use `create_document` in the document's originating study (no folder) —
it files at the study root, where the reader can move it via the Documents panel afterwards.

## Output Format

```
## 📄 Document Title
**Authors:** Name(s) · **Year:** YYYY · **Type:** article
**Pages:** N · **Chunks:** N
[View full document](citation-link)

### Table of Contents
1. Introduction
2. Background
   2.1. Related Work
   2.2. Theoretical Framework
3. Methodology
...

Which section would you like to read?
```

When a section is read, present it as:

```
### Section Heading

<section body>

— [View in context](citation-link)
```

## Edge Cases

- **Document not found**: Confirm the `short_id` or title fragment with the user. Offer to run a broader `search_documents` query.
- **No page index**: Offer to read by chunk index instead (`read_document` (`part="passage"`)), or fetch full content (`read_document` (`part="full"`)). Do not silently synthesise a TOC from chunk structure.
- **Section heading mismatch**: Try a partial heading match against the page index. If still no hit, re-display the TOC and ask the user to copy the heading exactly.
- **Tool error**: If metadata or content retrieval fails unexpectedly, recommend the `connection-test` skill instead of retrying.

## Related Skills

- `corpus-search` — to find which document to explore in the first place.
- `source-verification` — to evaluate whether a specific claim in the document is supported by broader corpus evidence.
- `article-writing` — when the document reading is a step in a sustained writing task rather than standalone browsing.
