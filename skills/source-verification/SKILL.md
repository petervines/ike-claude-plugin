---
name: source-verification
description: "This skill should be used when the user asks to \"verify this claim\", \"check if this is true\", \"is this true\", \"fact-check this\", \"is this supported by the sources\", \"fact-check against the corpus\", \"does the corpus confirm\", \"check this against the documents\", or needs to evaluate whether a specific claim is supported by corpus evidence."
version: 1.0.0
---

# Source Verification

## Purpose

Verify claims against corpus documents using structured evidence evaluation and the ike MCP tools. Produce a rigorous, citation-backed verdict that distinguishes supported claims from unsupported ones — and makes the evidential basis transparent at every step.

## Before Starting

Call `get_server_instructions` before doing anything else. The server may return corpus-specific verification guidance (preferred evidentiary standards, house rules, scope constraints) that overrides the defaults below. Apply that guidance for the rest of the session.

## Methodology

Execute all four steps in order for every verification request.

### Step 1 — Claim Decomposition

Break the claim into atomic, independently verifiable sub-claims. A sub-claim is a single proposition that can be confirmed or refuted on its own without requiring any other sub-claim to be true.

Example: "Henderson argues that conscription caused a Liberal Party split in 1916" decomposes into:

1. Did Henderson make this argument?
2. Was there a Liberal Party split?
3. Did it occur in 1916?
4. Was conscription the cause?

Search for each sub-claim independently. A claim may be partially supported — only some sub-claims have evidence — so treat each one as a separate investigation rather than searching for the compound statement as a whole.

If the original claim is already atomic (a single verifiable proposition), proceed directly to Step 2 with that one sub-claim.

### Step 2 — Evidence Collection

For each sub-claim, run targeted searches to gather evidence:

- Run `search_documents` with multiple query formulations per sub-claim: the direct statement, synonyms, related concepts, and the negative or alternative framing
- For results with high relevance scores, call `get_document_chunk` to read the full passage in its surrounding context — do not rely on snippet text alone
- Call `get_page_index` for high-relevance chunks to understand where in the document the evidence sits; chapter and section context affects interpretation
- Search actively for counter-evidence — run at least one query per sub-claim explicitly looking for sources that might contradict it
- Track every source consulted, including those that returned no relevant evidence; the absence of a hit is itself informative

Do not stop at the first confirming result. Continue searching until either multiple independent sources agree or the search space is exhausted.

### Step 3 — Evidence Evaluation

Apply the four-level verdict scale to each sub-claim:

- **SUPPORTED** — direct, explicit confirmation in source text. The source clearly states or demonstrates the claim without requiring inference.
- **PARTIALLY SUPPORTED** — circumstantial, indirect, or incomplete support. The source is consistent with the claim but does not directly confirm it, confirms only part of it, or requires meaningful interpretation to connect to the claim.
- **CONTRADICTED** — explicit counter-evidence found. The source directly states or demonstrates the opposite of the claim, or establishes that a key factual element of the claim is wrong.
- **INSUFFICIENT EVIDENCE** — no relevant material in the corpus. The corpus does not address this specific point — this is not a negative verdict, merely a statement about corpus coverage.

For each sub-claim, also assign a confidence level:

- **High** — multiple independent sources agree; evidence is direct and explicit; sources are authoritative on this specific topic
- **Medium** — single strong source with direct evidence, or multiple sources with indirect evidence
- **Low** — single source with indirect evidence; evidence requires significant interpretation; sources are peripheral to the topic

The overall verdict for the complete claim follows the weakest sub-claim:

- If any sub-claim is CONTRADICTED, the overall claim cannot be SUPPORTED
- If sub-claims are mixed between SUPPORTED and INSUFFICIENT EVIDENCE, the overall verdict is PARTIALLY SUPPORTED
- All sub-claims must be SUPPORTED (with at least medium confidence) for the overall claim to be SUPPORTED

See `references/evidence-standards.md` for detailed criteria, examples, and guidance on edge cases.

### Step 4 — Output

Present findings in this structure:

**1. Overall Verdict**
State the single verdict for the complete claim and the overall confidence level. Follow with one or two sentences summarising the key finding.

**2. Sub-claim Breakdown**
A table listing each sub-claim with its verdict, confidence level, and the key evidence location (author, page numbers, chapter/section context) driving that assessment.

**3. Evidence Detail**
For each sub-claim, present the specific passages that support or contradict it with full source attribution. Quote directly where possible; paraphrase only when the relevant content spans too much text to quote in full. Always cite using human-readable references: author, title, page number(s), and chapter/section context — never chunk indices or other internal system identifiers.

**4. Sources Consulted**
A complete list of every source location examined, with `get_citation_link` viewer URLs. Label each entry with author, title, and page range — the viewer URL handles scrolling to the right location, but the label must be meaningful without clicking through. Include sources that yielded no relevant evidence — negative evidence is informative and must be reported. Note briefly what was found or not found for each source.

## Important Principles

- **Human-readable citations only**: Never use chunk indices, short_ids, or other internal system identifiers as citation labels. Always cite by author, title, page number(s), and chapter/section context. Use `page_start`/`page_end` from search results for page numbers, and `heading_text` or `get_page_index` for section context. The `get_citation_link` viewer URL is for linking — the label must be meaningful without clicking through.
- Absence of evidence is not evidence of absence. INSUFFICIENT EVIDENCE means the corpus does not address the point, not that the claim is false.
- Always check for counter-evidence, not just confirming evidence.
- Cite every source consulted, including those that did not support the claim.
- Be precise about what the sources actually say versus what they imply. Never strengthen language beyond what the evidence supports.
- When sources conflict, report the conflict rather than resolving it silently by selecting one source over another.
- Do not interpret silence as corroboration. If the corpus covers the general topic area but does not specifically address the claim, rate the sub-claim as INSUFFICIENT EVIDENCE — not PARTIALLY SUPPORTED.

## Detailed Reference

Full verdict criteria, confidence scoring rules, conflict-handling guidance, per-source assessment table format, and the output template are in `references/evidence-standards.md`. Consult that file for any case not clearly resolved by the summary above.
