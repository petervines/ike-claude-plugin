# Search Strategy Reference

Guidance for constructing effective corpus searches during academic reviews. Apply these patterns in Phase 1 (Discovery) and Phase 2 (Source Assessment) of the review workflow.

---

## Query Construction Patterns

### Broad Topic Queries

Use natural language describing the subject area. The goal is to cast a wide net and understand what the corpus contains before narrowing.

- Describe the topic as you would in an abstract or introduction sentence.
- Avoid overly technical or jargon-heavy phrasing on the first pass — the corpus may use different terminology.
- Example: for a review on judicial discretion in sentencing, start with "judge discretion sentencing" before trying "individualised sentencing" or "sentencing guidelines".

### Specific Term Queries

Names, dates, technical terms, or concepts likely to appear verbatim in relevant passages.

- Proper nouns: authors, key theorists, landmark cases, place names, legislation titles.
- Technical vocabulary: domain-specific terms that sources in the field use consistently.
- Dates and events: years, periods, or named events that bound the topic.
- Acronyms and abbreviations: try both expanded and abbreviated forms.

### Methodological Queries

Combine research methods or analytic approaches with the topic to surface sources that engage with *how* the topic has been studied.

- Combine the topic with terms like: "empirical study", "case study", "meta-analysis", "systematic review", "qualitative analysis", "archival research", "comparative analysis", "survey data".
- Example: "sentencing empirical study" or "judicial discretion comparative analysis".
- These queries often surface methodologically rigorous sources that may not rank highly on pure topic relevance.

### Contrarian Queries

Surface dissenting views, criticisms, and counter-arguments — essential for a balanced review.

- Combine the topic with: "criticism", "critique", "limitations", "counter-argument", "contested", "debate", "challenge", "problem with", "failure".
- Example: "sentencing guidelines criticism" or "judicial discretion limitations".
- Do not skip these queries. A review that only finds confirming sources is incomplete.

### Cross-Disciplinary Queries

Adjacent fields may approach the topic from a different angle or use different evidence.

- Identify 1–2 disciplines adjacent to the primary focus and search for the topic from that vantage.
- Example: for a legal topic, try a sociological or criminological angle; for a clinical topic, try an epidemiological or policy angle.
- These queries often surface the most interesting contrasts and gaps.

---

## Covering a Topic Space

### Start Wide, Then Narrow

Begin with broad queries to map the landscape. Use what you find to inform more targeted follow-up queries.

1. Run the broad topic query first.
2. Scan the first 5–10 results for terminology — note field-specific terms, key authors, and recurring concepts.
3. Use those terms in subsequent specific and methodological queries.
4. Run contrarian queries last, after the positive landscape is mapped.

### Use Results to Discover New Search Terms

Retrieved passages often contain the vocabulary you need for the next query. When a passage uses a term you had not anticipated, search for that term directly.

### Track Cross-Query Frequency

Documents that appear in results across multiple different queries are likely central to the topic. Note these and prioritise them for Phase 2 assessment. A document that surfaces in the broad query, a specific term query, *and* a methodological query is almost certainly worth deep reading.

### Check `list_documents` for Title-Evident Sources

Some documents are relevant based on their title alone but may not surface in search because of passage-level relevance scoring. After running search queries:

- Call `list_documents` to browse available titles.
- Flag any titles that suggest strong relevance to the review topic.
- Include those documents in Phase 2 assessment even if they did not appear in search results.

---

## Tool Selection Guide

| Situation | Tool to Use |
|---|---|
| Starting discovery — need to map the topic across the corpus | `search_documents` with broad query |
| Need to find a specific term, name, or passage verbatim | `search_documents` with specific term query |
| Want to understand what a document covers before reading it | `get_page_index` |
| Browsing available documents by title | `list_documents` |
| Reading a known section in depth | `get_document_section` |
| Retrieving a specific passage for direct quotation | `get_document_chunk` |
| Retrieving a short document in full when section structure is unclear | `get_document_content` |
| Checking publication year, authors, source type | `get_document_metadata` |

Prefer `get_document_section` over `get_document_content` unless the document is short or its section structure is absent from the page index. Full-document retrieval consumes significant context and is rarely necessary when section-level retrieval is available.

---

## Iterative Refinement

### After Initial Broad Search

1. Identify the 3–5 most relevant results.
2. Extract key terms and concepts from those results.
3. Run targeted queries using those terms to find additional sources.
4. If relevant results cluster around a particular document, scope subsequent searches to that document using `search_documents` with a `document_id` filter where supported.

### When Results Plateau

If additional queries keep returning the same documents, the search space is likely exhausted. At this point:

- Confirm coverage with `list_documents`.
- Proceed to Phase 2 assessment with the candidate pool you have.
- Note any apparent gaps in the review's landscape section.

### Broadening After Narrow Results

If initial specific queries return few results:

- Remove the most specific term and re-run.
- Try synonyms or alternative phrasings.
- Broaden the temporal or geographic scope if the query was implicitly bounded.

---

## Decision Points

### Too Few Sources (fewer than 5 candidates)

1. Broaden search terms — remove the most specific constraints and re-run.
2. Try synonyms, related concepts, and adjacent disciplinary terminology.
3. Call `list_documents` to check whether relevant documents exist but did not surface in search.
4. Consider whether the topic is too narrow — discuss with the user whether to broaden the review scope.
5. If the corpus genuinely lacks coverage, note this limitation explicitly in the review rather than padding with peripheral sources.

### Too Many Sources (more than 20 strong candidates)

1. Narrow the review focus — discuss with the user whether the topic should be scoped more tightly.
2. Apply stricter inclusion criteria in Phase 2: prioritise recency, directness of relevance, and source authority.
3. Demote borderline sources to "supporting citations only" — they can be mentioned briefly without full deep reading.
4. Document which sources were deprioritised and why, in case the user wants to revisit.

### No Relevant Documents

1. Try alternative phrasings and synonyms before concluding the corpus lacks coverage.
2. Try cross-disciplinary queries — the topic may be covered under different terminology in an adjacent field.
3. If no queries return relevant results, discuss with the user. Options include:
   - Narrowing the topic to what the corpus does cover.
   - Acknowledging limited coverage explicitly and scoping the review accordingly.
   - Noting the gap as a finding in itself, if the absence of coverage is meaningful.
4. Do not produce a review that overstates the evidence. A short, honest review with limited sources is preferable to a padded review with peripheral sources misrepresented as directly relevant.

---

## Common Pitfalls

- **Running only one or two queries**: a single broad query misses sources that use different terminology. Always run at least 3 queries with different angles.
- **Skipping contrarian queries**: reviews that only surface confirming sources appear one-sided and miss contested areas.
- **Reading before assessing**: committing to deep reading before Phase 2 assessment wastes context on sources that would be excluded by the inclusion criteria.
- **Ignoring `list_documents`**: title-evident sources are a quick win that search alone can miss.
- **Conflating search coverage with topic coverage**: the corpus may not contain literature on the topic. Distinguish "the corpus covers this well" from "this topic is well-covered in the literature".
