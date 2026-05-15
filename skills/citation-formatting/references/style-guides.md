# Citation Style Guides

Overview of supported citation formats and shared rules that apply across all styles. Per-format templates are in companion files.

---

## Format Overview

| Format | Key | Inline | End Matter | Best For | Reference |
|---|---|---|---|---|---|
| Chicago Notes & Bibliography | `chicago` *(default)* | `[^N]` footnotes | Bibliography: Primary / Secondary | Humanities, history, archival work | `chicago.md` |
| Chicago Author-Date | `chicago-author-date` | `(Author Year, page)` | References (flat alphabetical) | Social sciences | `chicago-author-date.md` |
| Taylor & Francis Harvard | `tf-harvard` | `(Surname, Year, p. #)` | References (flat alphabetical) | T&F journal submissions | `tf-harvard.md` |
| MHRA Footnotes | `mhra` | `[^N]` footnotes | Bibliography (flat, no split) | Modern languages, literary criticism (UK) | `mhra.md` |

When no format is specified, use `chicago`.

For full citation patterns, footnote/reference templates, and source type examples, consult the per-format file listed above.

---

## Shared Rules

### Verified vs Unverified Citations

**Verified (corpus) citations:**
- The document exists in the ike corpus.
- Metadata was retrieved via `get_document_metadata`.
- A viewer URL was obtained via `get_citation_link(short_id)`.
- The bibliography/reference list entry ends with `[View](<viewer_url>)`.
- Text and page numbers cited were taken from content retrieved via MCP tools, or supplied by the user from those retrieved documents.

**Unverified (manual) citations:**
- The user supplied bibliographic details directly (author, title, year, etc.).
- Format the entry identically to a verified entry for the chosen style.
- Append `[unverified]` immediately after the entry.
- Do not include a viewer link.
- Do not call `get_citation_link` for unverified sources.

In the bibliography or reference list, verified and unverified sources may be intermixed within a section (alphabetically), but each unverified entry must carry its `[unverified]` label so readers can distinguish them.

### Viewer Links

Corpus (verified) sources get a viewer link appended to their bibliography/reference list entry:

```
[View](<viewer_url>)
```

Obtain `<viewer_url>` by calling `get_citation_link(short_id)`. The `short_id` is the ike document identifier — never use `composite_hash` or any internal identifier.

Do not use presigned PDF URLs. Always use the viewer URL from `get_citation_link`.

### External URLs and DOIs

When metadata includes a DOI, use it in preference to any other URL:

```
https://doi.org/10.XXXX/XXXXXXX
```

If no DOI is present, use PubMed, archive.org, or the publisher URL from metadata, in that order of preference.

For online-only sources in footnote styles (Chicago, MHRA), include the URL or DOI at the end of the footnote. For author-date styles, include it at the end of the reference list entry.

### Page Ranges

Use an en-dash (–) not a hyphen (-) for page ranges: `pp. 45–52`, not `pp. 45-52`.

Elide page ranges consistently: Chicago uses full numbers (`45–52`); T&F Harvard and MHRA also use full numbers.

### Edge Cases

#### Multiple Works by the Same Author

When two or more works by the same author appear in the bibliography or reference list, arrange them chronologically (earliest first) under that author's name. In Chicago bibliography, repeat the full author name for each entry (do not use a long dash). In reference lists (tf-harvard, chicago-author-date), repeat the full author name.

For same author, same year: append `a`, `b`, `c` to the year in both the inline citation and the reference list entry. Determine the letter assignment alphabetically by title.

#### Author as Part of a Sentence

When the author's name appears naturally in the text, use the parenthetical without the name:

> Anderson (1983, 45) argues... *(author-date)*
> Anderson notes that...[^4] *(footnote styles — footnote still needed)*

#### Quoted Material Within Quotes

Chicago and T&F Harvard: outer quotes are double (`"..."`), inner quotes are single (`'...'`).
MHRA: outer quotes are single (`'...'`), inner quotes are double (`"..."`).

#### Ellipsis in Quotations

Use `...` (three periods with spaces around them) to indicate omitted material: `"the first concern ... proved unfounded"`.

#### Emphasis Added

If emphasis is added to a quotation, note it in the footnote or parenthetical: `(emphasis added)`.

#### No Author

If no author is identified, begin the citation with the title. In footnote styles, use the full title in the footnote and a shortened title in subsequent references. In author-date styles, use a short title in place of the author surname in the inline citation.

Example (Chicago footnote):
```
[^1]: *Title of Anonymous Work* (Place: Publisher, Year), page.
[^4]: *Short Title*, page.
```

Example (author-date):
```
(*Short Title* Year, page)
```

#### Corporate or Institutional Author

Use the institution name in place of a personal author. In author-date inline citations, use an abbreviation if the full name is long, with the full form in the reference list.

#### No Page Number

When citing a source with no page numbers (e.g., an ebook without page references, or a webpage):
- Chicago/MHRA: omit the page from the footnote. Add a section heading, paragraph number, or chapter reference if available.
- Author-date: omit the page from the inline citation: `(Anderson 1983)`.

#### No Publication Year

Use `n.d.` (no date) in place of the year: `(Anderson, n.d.)` or `Anderson, n.d., *Title*...`

#### Translated Work (Citing Original Language)

When it is important to indicate the original language publication:
```
[^N]: Firstname Lastname, *Title in Original Language*, trans. Translator Name (Place: Publisher, Year), page. Originally published as *Original Title* (Original Place: Original Publisher, Original Year).
```
