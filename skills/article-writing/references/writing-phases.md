# Writing Phases — Expanded Guidance

Detailed guidance for each phase of the article-writing workflow. The SKILL.md provides the overview; this file expands with strategies, decision points, and examples.

## Phase 0: Assignment Setup

### When to Create an Assignment

**Create an assignment** for any sustained writing task: articles, papers, reviews, essays, historiographical analyses.

**Skip assignment creation** for quick tasks: single search, document exploration, citation verification. Execute these directly using commands or other skills.

### Brief Building — Two Modes

After establishing the topic, offer a choice:

> *"I have enough to draft a brief for review — shall I generate it, or would it be better to discuss the scope further first?"*

**Generate mode** (fast): Infer topic, scope, audience, style, word count, and structure from the initial prompt. Write a brief and present for approval.

**Conversational mode** (thorough): Walk through brief sections 2–3 questions at a time:

1. **Topic & scope** — subject, boundaries, central question or thesis
2. **Audience & style** — target reader, writing style, tone
3. **Specifications** — word count target, structural preferences
4. **Sources & angles** — required documents, preferred angle, sources to avoid

### Citation Format Selection

The citation format is decided during Phase 0. Default is `chicago`.

- **Conversational mode**: Ask as part of "Audience & style" — e.g., "What citation style? Chicago footnotes is the default, but if targeting a specific journal the style can be matched."
- **Generate mode**: Infer from the target journal name (e.g., *Journal of War & Culture Studies* → `tf-harvard`). Default to `chicago` if no journal specified.
- **Valid values**: `chicago`, `tf-harvard`, `mhra`, `chicago-author-date`

### Non-Negotiable Defaults

Always included, never asked:
- Accurate citations with page numbers from corpus documents
- All corpus citations verified against source text

### Approval Protocol

1. Present a summary of the brief
2. Request explicit approval — "Does this capture the intent, or should anything be adjusted?"
3. On approval, proceed to Phase 1
4. On changes, update and re-present

### Amendment Protocol

The brief can be updated during later phases if scope needs to change:
1. Propose the specific change
2. On approval, update the brief
3. Continue with the updated scope

## Phase 1: Discovery & Source Selection

### Search Strategies

**Broad topic search** — start wide to understand coverage:

Call `search_documents` with the main topic in natural language. Review results for document diversity — note `document_title`, `authors`, and page numbers to identify which documents have the richest coverage.

**Specific term search** — find exact terms and names:

Search for proper nouns, dates, and technical terminology. These may not surface in broad semantic searches.

**Document-scoped exploration** — drill into a promising source:

After identifying a promising document via search, call `get_page_index` to map its structure. Then use `get_document_section` to read relevant chapters or sections.

**Iterative refinement**:
1. Start with broad topic terms
2. Note key terms and names from initial results
3. Search for those specific terms
4. Drill into the most relevant documents
5. Repeat until coverage is clear

### Source Evaluation Criteria

When assessing a document's usefulness:

- **Relevance** — does it address the article's central question?
- **Depth** — does it provide detailed analysis or just overview?
- **Quotability** — are there specific passages worth citing?
- **Authority** — primary source, or respected secondary work?
- **Coverage** — which sections of the planned article can it support?
- **Recency** — is it the most current scholarship available?

### Decision Points

- **Too few sources**: Broaden search terms, check all documents via `list_documents`, consider whether the corpus has sufficient coverage for the planned scope.
- **Too many sources**: Narrow the article focus, select the strongest 3–5 primary sources, use others for supporting citations only.
- **No relevant documents**: Discuss with the user — the topic may need manual citations for sources outside the corpus, or the article scope may need adjustment.

## Phase 2: Outline & Planning

### Structure Templates

**Standard analytical article:**
```
1. Introduction — thesis, scope, significance
2. Literature Context — situate within existing scholarship
3. Primary Analysis (2–3 sections) — core argument with evidence
4. Comparative/Critical Analysis — synthesis and evaluation
5. Conclusion — summary, contribution, gaps
```

**Book review / historiographical essay:**
```
1. Introduction — book overview, thesis statement
2. Summary of Central Argument — key claims
3. Source Methodology Assessment — evidence and approach
4. Strengths and Contributions
5. Limitations and Gaps
6. Broader Context — how it fits in the field
7. Conclusion — overall assessment
```

**Primary source analysis:**
```
1. Introduction — source description and significance
2. Historical Context — when, where, why produced
3. Content Analysis (2–3 sections) — what the source reveals
4. Reliability Assessment — bias, perspective, limitations
5. Historiographical Impact — how scholars have used it
6. Conclusion — contribution to understanding
```

### Word Count Allocation

**Proportional allocation** — distribute by argument weight:
- Introduction: 8–10% of total
- Each body section: proportional to argument complexity
- Conclusion: 10–12% of total

**Example for 10,000-word article:**
```
Target: 10,000 words
1. Introduction (800 words) — 8%
2. Central Argument (2,000 words) — 20%
3. Key Analysis (2,500 words) — 25%
4. Methodology Assessment (2,000 words) — 20%
5. Comparative Analysis (1,500 words) — 15%
6. Conclusion (1,200 words) — 12%
```

**Adjustment rules:**
- If a section runs long, identify which other section absorbs the cut
- Introduction and conclusion are flexible — can expand or contract by a few hundred words
- Never allocate less than 500 words to a section — merge into an adjacent section if shorter

### Source-to-Section Mapping

Map discovered sources to outline sections before drafting:

```
Section 2: Central Argument
  Primary: Document A sections 3–5, Document B introduction
  Supporting: Document C chapter 7

Section 3: Key Analysis
  Primary: Document A section 7
  Supporting: Document D, Document E
```

This mapping ensures:
- Every section has source support before drafting begins
- No source is over-relied upon across multiple sections
- Gaps in source coverage are identified early

### Brief Alignment Check

After outline refinement, verify alignment with the assignment brief:
- Word count target matches
- Structure type matches
- All required sources mapped to sections
- Scope boundaries respected

If the outline reveals the brief needs adjustment, propose an amendment before proceeding.

## Phase 3: Section-by-Section Drafting

### Section Workflow

For each section in the outline:

1. **Retrieve passages** — call `search_documents` and `get_document_section` or `get_document_chunk` for mapped sources
2. **Draft the section** — write academic prose integrating evidence with analysis
3. **Insert citations** — add citations in the format from the brief, with page numbers
4. **Check word count** — verify against the section's allocation
5. **Present to user** — show the draft for review and feedback
6. **Revise if needed** — incorporate feedback before moving on

### Citation Insertion Patterns

Apply the citation format from the assignment brief. See the citation-formatting skill's per-format reference files (`references/chicago.md`, etc.) for complete per-format rules.

**Footnote formats** (`chicago`, `mhra`):

Direct quote with footnote:
```markdown
Henderson argues that conscription was "the defining political crisis of 1916."[^1]

[^1]: James Henderson, *British Conscription Policy in the Great War* (Cambridge: Cambridge University Press, 2023), 47.
```

MHRA variant — add `p.` prefix:
```markdown
[^1]: James Henderson, *British Conscription Policy* (Cambridge: Cambridge University Press, 2023), p. 47.
```

Subsequent reference (shortened form):
```markdown
[^5]: Henderson, *British Conscription Policy*, 89.
```

**Author-date formats** (`tf-harvard`, `chicago-author-date`):

T&F Harvard:
```markdown
Henderson argues that conscription was "the defining political crisis of 1916" (Henderson, 2023, p. 47).
```

Chicago Author-Date:
```markdown
Henderson argues that conscription was "the defining political crisis of 1916" (Henderson 2023, 47).
```

### Quote Handling

**Verifying quotes against the source:**

Before including any direct quote, retrieve the source chunk with `get_document_chunk` or the section with `get_document_section`. Compare the quoted text against the retrieved passage. Include page numbers from the chunk metadata.

- Never paraphrase a quote from memory
- If a quote spans multiple pages, use the format "47–48" for the page range
- Omit the page number entirely rather than guessing

**Block quotes** (40+ words):
```markdown
Henderson describes the political dynamics:

> The conscription crisis of 1916 revealed fundamental tensions within the Liberal
> Party that had been suppressed since the outbreak of war. Asquith's attempt to
> navigate between voluntarist and conscriptionist factions ultimately satisfied
> neither camp.[^5]

[^5]: Henderson, *British Conscription Policy*, 47–48.
```

### Progress Tracking

After completing each section, note:
- Section name and word count
- Number of sources cited
- Cumulative word count vs target

Inform the user of progress at each checkpoint.

### Revision Workflows

**User requests expansion:**
1. Identify which arguments or evidence can be developed further
2. Search for additional supporting passages
3. Draft additional paragraphs maintaining the section's flow
4. Recheck word count

**User requests cuts:**
1. Identify the weakest paragraphs (least essential to the argument)
2. Remove or condense, preserving citations for remaining claims
3. Recheck word count

**User requests restructuring:**
1. Move content between sections as needed
2. Update footnote numbering (sequential through entire article)
3. Verify citations still match their text context

## Phase 4: Review & Refinement

### Citation Verification Workflow

For every citation in the article:

1. **Retrieve the source** — call `get_document_chunk` or `get_document_section`
2. **Compare quote to source** — verify the quoted text matches the retrieved passage
3. **Verify page number** — confirm the cited page matches the chunk metadata
4. **Check formatting** — ensure the citation follows the conventions for the article's format

**Common issues to catch:**
- Misquoted text (words changed or omitted without ellipsis)
- Wrong page numbers (especially after editing or moving content)
- Inconsistent author name formatting across footnotes
- Missing shortened form for subsequent references (footnote formats)

### Bibliography Generation

The end matter structure depends on the citation format. See the citation-formatting skill's per-format reference files (`references/chicago.md`, etc.) for complete entry format patterns.

**Steps (all formats):**
1. Collect all unique sources cited in the article
2. Format each entry in the style matching the assignment's citation format
3. For corpus sources, call `get_citation_link` to generate viewer URLs
4. For external sources, include DOI or other URLs from metadata
5. Alphabetise entries (for `chicago`, alphabetise within each Primary/Secondary category)

### Consistency Checks

- **Author names** — same format throughout (e.g., always "Henderson" not sometimes "J. Henderson")
- **Title formatting** — italics for books, quotes for articles, consistently applied
- **Footnote numbering** — sequential from `[^1]` through the entire article, no gaps
- **Cross-references** — any internal references ("as discussed in Section 2") are accurate
- **Terminology** — consistent use of terms throughout
- **Date formats** — consistent style
