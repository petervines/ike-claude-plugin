# Evidence Standards

Detailed criteria for applying the four-level verdict scale, assigning confidence, handling conflicting evidence, and formatting verification output. Consult this file for any edge case not resolved by the summary in `SKILL.md`.

---

## Verdict Level Criteria

### SUPPORTED

Apply SUPPORTED when:

- The source explicitly states the claim or its logical equivalent in plain language
- Multiple sources independently confirm the same point without cross-contamination (i.e., they are not all citing a single upstream source)
- The evidence is direct, not inferred — a reasonable reader would reach the same conclusion without it being explained
- The timeframe, scope, and specifics in the source match the claim precisely

Do not apply SUPPORTED if:

- The evidence requires inferential steps to connect to the claim
- Only part of the claim is confirmed and the rest lacks evidence
- The confirming source is itself unreliable or peripheral to the claim's domain

**Example**: Claim — "Henderson wrote about conscription in his 1916 monograph."
Source evidence — document metadata shows: Author: Henderson, W.O.; Title: *British Conscription Policy in the Great War*, 1916.
Verdict: SUPPORTED (High confidence — direct match in authoritative metadata).

---

### PARTIALLY SUPPORTED

Apply PARTIALLY SUPPORTED when:

- The source is consistent with the claim but does not directly state it
- Only a subset of a multi-part claim is confirmed and the rest lacks evidence
- The evidence requires reasonable but non-trivial interpretation or inference
- The timeframe, scope, or specifics in the source do not exactly match the claim (e.g., the source discusses 1915–1917, but the claim asserts specifically 1916)
- The source confirms the general phenomenon but not the specific causal or attributive framing in the claim

**Example**: Claim — "Conscription caused the Liberal Party split."
Source evidence — a passage discusses Liberal divisions over conscription, lists conscription as one of several factors in Liberal fragmentation, and attributes the split primarily to leadership conflicts.
Verdict: PARTIALLY SUPPORTED (Medium confidence — conscription is implicated but not identified as the singular cause).

---

### CONTRADICTED

Apply CONTRADICTED when:

- The source directly states the opposite of the claim
- The source provides evidence that is logically incompatible with the claim being true
- A key factual element of the claim (date, person, event, causal relationship) is demonstrably wrong per the source
- Multiple sources agree the claim is false or substantially inaccurate

Do not apply CONTRADICTED based on:

- Absence of confirming evidence alone
- A source that simply does not mention the claim
- Disputed claims where evidence is mixed (use PARTIALLY SUPPORTED instead)

**Example**: Claim — "Conscription was introduced in Britain in 1915."
Source evidence — passage: "The Military Service Act, which introduced compulsory military service, was passed by Parliament in January 1916."
Verdict: CONTRADICTED (High confidence — direct factual conflict on the date).

---

### INSUFFICIENT EVIDENCE

Apply INSUFFICIENT EVIDENCE when:

- No sources in the corpus address the topic of the claim
- Sources mention the topic in passing but do not engage with the specific proposition
- The corpus covers the general domain but lacks the specificity required to evaluate the claim
- Search queries with multiple formulations return no relevant results

Important distinctions:

- "The corpus doesn't cover this at all" → INSUFFICIENT EVIDENCE
- "The corpus covers this area extensively but never mentions this specific point" → still INSUFFICIENT EVIDENCE, but note this explicitly — the silence of otherwise comprehensive sources is worth flagging
- "The corpus has one tangentially related result that requires several inferential leaps to connect" → INSUFFICIENT EVIDENCE, not PARTIALLY SUPPORTED

Do not stretch thin or tangential matches into PARTIALLY SUPPORTED to avoid this verdict. The bar for PARTIALLY SUPPORTED is that a reasonable reader would see the connection without it being explained.

---

## Confidence Scoring

### High Confidence

Assign High when:

- Two or more independent sources directly confirm the sub-claim
- The confirming source is authoritative on the specific topic of the claim (e.g., a monograph on conscription policy for a claim about conscription policy)
- The evidence is explicit and requires no interpretation
- There is no counter-evidence

### Medium Confidence

Assign Medium when:

- A single strong source provides direct evidence
- Multiple sources provide indirect or circumstantial evidence that collectively supports the claim
- The confirming source is credible but not specifically focused on the claim's topic
- There is weak or ambiguous counter-evidence that does not rise to CONTRADICTED

### Low Confidence

Assign Low when:

- A single source provides indirect or inferential evidence only
- Evidence requires significant interpretation to apply to the claim
- Sources are peripheral to the topic (e.g., a passing mention in an unrelated chapter)
- There is meaningful counter-evidence alongside confirming evidence

---

## Handling Absence of Evidence

The distinction between these two situations matters and must be stated explicitly in the output:

**Corpus does not cover this topic**: Run broad searches on the topic area. If the corpus has no documents touching the general subject matter, record this as INSUFFICIENT EVIDENCE and note the corpus scope.

**Corpus covers this area but the claim isn't addressed**: If documents extensively discuss the surrounding context (same period, same actors, same events) but never mention the specific claim, note this explicitly. This is still INSUFFICIENT EVIDENCE — do not infer contradiction from omission — but it is stronger grounds for scepticism than a simple corpus gap, and the user should know.

Always report the scope of the search: how many corpora were searched, approximately how many documents, and what query formulations were tried.

---

## Handling Conflicting Evidence

When sources disagree about the same factual point:

1. Present both sides with full attribution — do not silently choose one source
2. Note the nature of the conflict: is it a factual dispute (different dates, different actors) or an interpretive one (different causal explanations)?
3. Weigh the evidence using these criteria, in order:
   - **Directness**: explicit statements outweigh inferences
   - **Specificity**: sources focused on the exact topic outweigh peripheral mentions
   - **Number**: more corroborating sources outweigh fewer, but check for shared upstream dependency
   - **Recency**: more recent scholarship may supersede earlier claims, but this is domain-dependent
4. Apply these verdicts for conflicting evidence:
   - Factual conflict with strong evidence on both sides → CONTRADICTED for the specific claim, with explanation
   - Interpretive conflict (different explanations of the same event) → PARTIALLY SUPPORTED, noting the scholarly debate
   - One strong source confirms, one weak source contradicts → SUPPORTED (Medium confidence), with the counter-evidence noted

Never present a verdict that suppresses a source's view. Even a minority position in the evidence must appear in the output.

---

## Per-Source Assessment Table

For each source consulted, record:

| Source | Location | Passage | Relevance | Verdict Contribution | Confidence |
|--------|----------|---------|-----------|---------------------|------------|
| Author, Title | Ch./Section, pp. N–M | Key quote or paraphrase (keep under 30 words) | Direct / Indirect / None | Supports / Contradicts / Neutral | High / Med / Low |

- **Source**: Author and document title — never use internal identifiers like chunk indices or short_ids as the primary reference
- **Location**: Chapter or section name and page number(s) from `page_start`/`page_end` in search results (where `search_documents` takes `response_format`, only a `"detailed"` search returns them), or from `read_document` (`part="toc"`) — this is what makes the citation meaningful to a reader
- **Direct relevance**: the passage explicitly addresses the sub-claim
- **Indirect relevance**: the passage addresses the same topic or context but does not directly engage with the sub-claim
- **None**: the source was searched but returned no relevant content

Include every source consulted in this table, including no-result searches. A row with Relevance: None and Verdict Contribution: Neutral is valid and required.

---

## Overall Verdict Aggregation

The overall verdict is derived from the sub-claim verdicts using these rules:

| Sub-claim verdicts | Overall verdict |
|--------------------|----------------|
| All SUPPORTED | SUPPORTED |
| Mix of SUPPORTED and PARTIALLY SUPPORTED | PARTIALLY SUPPORTED |
| Mix of SUPPORTED and INSUFFICIENT EVIDENCE | PARTIALLY SUPPORTED |
| Any CONTRADICTED (regardless of others) | CONTRADICTED or PARTIALLY SUPPORTED* |
| All INSUFFICIENT EVIDENCE | INSUFFICIENT EVIDENCE |

*Use CONTRADICTED overall if the contradicted sub-claim is central to the claim. Use PARTIALLY SUPPORTED if the contradicted sub-claim is peripheral and the core claim is otherwise supported — but always disclose the contradiction explicitly.

Overall confidence follows the lowest-confidence sub-claim that carries evidential weight. A single INSUFFICIENT EVIDENCE sub-claim does not drag down the overall confidence if the remaining sub-claims are well-evidenced; note the gap separately.

---

## Output Template

```
## Verification: [Original Claim]

### Overall Verdict: [VERDICT] (Confidence: [High / Medium / Low])

[1–2 sentence summary of the key finding.]

### Sub-claim Analysis

| Sub-claim | Verdict | Confidence | Key Evidence |
|-----------|---------|------------|------------|
| [sub-claim 1] | SUPPORTED | High | Author, Ch. N (pp. X–Y) |
| [sub-claim 2] | PARTIALLY SUPPORTED | Medium | Author, Ch. N (p. X) |
| [sub-claim 3] | INSUFFICIENT EVIDENCE | — | — |

### Evidence Detail

#### Sub-claim 1: [statement]

[Specific passages with source attribution. Quote directly where possible.]

**Author, Title** — Ch./Section Name (pp. X–Y; [view source](viewer_url)):
> "[Direct quote from the passage]"

Assessment: [Why this passage supports/contradicts/does not address the sub-claim.]

#### Sub-claim 2: [statement]

[Specific passages and analysis.]

---

### Sources Consulted

Searched [N] corpora, [M] documents. Query formulations used: [list queries].

| Location | Pages | Finding |
|----------|-------|---------|
| [Ch./Section Name](viewer_url) | pp. N–M | [Brief note: what was found] |
| [Ch./Section Name](viewer_url) | p. N | [Brief note, or "No relevant content found."] |
```

---

## Common Pitfalls

- **Confirmation bias in search**: do not stop searching once confirming evidence is found. Run counter-evidence queries for every sub-claim.
- **Overfitting to corpus**: INSUFFICIENT EVIDENCE does not mean the claim is false. State corpus limitations clearly rather than implying the claim lacks basis.
- **Quote mining**: retrieve the full passage via `read_document` (`part="passage"`) before citing. A sentence taken out of context can misrepresent the source's meaning.
- **Treating inference as direct evidence**: if reaching the sub-claim from the source requires more than one logical step, the relevance is Indirect and the contribution is at most PARTIALLY SUPPORTED.
- **Ignoring chapter context**: use `read_document` (`part="toc"`) to check where in the document a chunk sits. An argument made in a chapter's conclusion carries more weight than an aside in an introductory survey.
- **Conflating correlation with causation in sources**: a source that describes two events occurring together does not confirm a causal claim — note the distinction explicitly.
