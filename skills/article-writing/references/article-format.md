# Article Format — Markdown Structure & Conventions

Formatting rules for articles produced with the article-writing skill. Covers structural elements, frontmatter schema, and markup conventions.

## Markdown Article Structure

An article is a single markdown file with this structure:

1. YAML frontmatter
2. Title heading (H1)
3. Body sections (H2)
4. Footnote definitions (interspersed or at section end)
5. Bibliography / References section (H2)

### Ordering Rules

- YAML frontmatter must be the first element in the file
- The H1 title immediately follows the frontmatter
- Body sections use H2 headings, subsections use H3
- The Bibliography/References is always the final H2 section
- Footnote definitions appear after the paragraph or section that references them

## YAML Frontmatter

Every article starts with a YAML frontmatter block:

```yaml
---
title: "Article Title: A Subtitle if Needed"
author: "Author Name"
date: 2026-04-03
target_words: 10000
tags: [topic, subtopic, period]
sources:
  - "Source Document Title"
  - "Another Source Title"
---
```

### Frontmatter Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `title` | string | Yes | Article title in quotes |
| `author` | string | Yes | Author name |
| `date` | date | Yes | Creation date (YYYY-MM-DD) |
| `target_words` | int | No | Target word count |
| `tags` | list | No | Lowercase, hyphen-separated topic tags |
| `sources` | list | No | Titles of corpus documents cited |

The `sources` field lists corpus document titles for cross-referencing. Include only documents actually cited in the article.

## Heading Hierarchy

```markdown
# Article Title                    — H1 (exactly one per article)
## Section Title                   — H2 (main body sections)
### Subsection Title               — H3 (within body sections)
## Bibliography                    — H2 (always last)
### Primary Sources                — H3 (chicago format only)
### Secondary Sources              — H3 (chicago format only)
```

**Rules:**
- Exactly one H1 heading (the article title, matching frontmatter `title`)
- Body sections are H2
- Subsections within body sections are H3
- Do not skip heading levels (no H1 → H3)
- Do not use H4 or deeper — restructure into separate H3 sections instead

## Section Ordering

**Typical article structure:**

```markdown
# Article Title

## Introduction
## [Body Section 1]
## [Body Section 2]
## [Body Section 3]
## Conclusion
## Bibliography
```

Body section titles depend on the article's outline. Common patterns:
- Named analytical sections: `## Henderson's Central Argument`
- Thematic sections: `## Source Methodology Assessment`

## Footnote Markup

### Inline Markers

For `chicago` and `mhra` formats, use `[^N]` where N is a sequential integer:

```markdown
Henderson argues that conscription was "the defining political crisis of 1916."[^1]
```

**Placement rules:**
- Place after closing punctuation: `text."[^1]`
- Place before a dash: `text[^1]—more text`
- Never place inside a quote: not `"text[^1]"` but `"text."[^1]`
- Number sequentially from `[^1]` through the entire article

Author-date formats (`tf-harvard`, `chicago-author-date`) use inline parenthetical citations instead of `[^N]` markers. See the citation-formatting skill's per-format reference files (`references/chicago.md`, etc.) for those patterns.

### Footnote Definitions

Use `[^N]:` followed by the citation:

```markdown
[^1]: James Henderson, *British Conscription Policy in the Great War* (Cambridge: Cambridge University Press, 2023), 47.
```

**Placement rules:**
- Place after the paragraph that references them, separated by a blank line
- Alternatively, collect at the end of each section
- Each definition must be on its own line
- Multi-line definitions: indent continuation lines with 2+ spaces

### Matching Rules

- Every `[^N]` marker must have exactly one `[^N]:` definition
- Every `[^N]:` definition must be referenced by at least one `[^N]` marker
- Numbering must be sequential with no gaps

## Bibliography / References Section

The heading and structure depend on the citation format:

| Format | Heading | Structure |
|---|---|---|
| `chicago` | `## Bibliography` | `### Primary Sources` + `### Secondary Sources` |
| `tf-harvard` | `## References` | Flat alphabetical list |
| `mhra` | `## Bibliography` | Flat alphabetical list |
| `chicago-author-date` | `## References` | Flat alphabetical list |

### Verified vs Unverified Sources

- **Corpus sources** (verified): text and page numbers retrieved from MCP tools. Include a viewer link from `get_citation_link`.
- **Manual sources** (unverified): bibliographic details provided by the user. No viewer link.

In `chicago` format:
- Corpus sources appear under **Primary Sources**
- Manual sources appear under **Secondary Sources**

In all other formats, both appear in the same flat alphabetical list. Corpus sources include the viewer link; manual sources do not.

### Viewer Links

Corpus sources include a viewer link at the end of the entry:

```markdown
- Henderson, James. *British Conscription Policy in the Great War*. Cambridge: Cambridge University Press, 2023. [View](<viewer_url>)
```

Generate the URL by calling `get_citation_link(short_id)`.

### Entry Format

Bibliography entries are unordered list items (`-`) with inverted author names:

```markdown
- Surname, First Name. *Book Title*. Place: Publisher, Year.
- Surname, First Name. "Article Title." *Journal* Vol, no. Issue (Year): pages.
```

See the citation-formatting skill's per-format reference files (`references/chicago.md`, etc.) for complete format patterns for every source type and citation style.

## Example Article Structure

```markdown
---
title: "British Conscription Policy: A Critical Review"
author: "Peter"
date: 2026-04-03
target_words: 10000
tags: [conscription, british-politics, wwi]
sources:
  - "British Conscription Policy in the Great War"
  - "Great Britain and the Creation of the League of Nations"
---

# British Conscription Policy: A Critical Review

## Introduction

Body text introducing the thesis and scope.[^1]

[^1]: James Henderson, *British Conscription Policy in the Great War* (Cambridge: Cambridge University Press, 2023), 1–3.

## Henderson's Central Argument

Analysis with citations from primary sources.[^2]

[^2]: Henderson, *British Conscription Policy*, 47.

## Conclusion

Summary and contribution.

## Bibliography

### Primary Sources

- Henderson, James. *British Conscription Policy in the Great War*. Cambridge: Cambridge University Press, 2023. [View](<viewer_url>)

### Secondary Sources

- Egerton, George W. *Great Britain and the Creation of the League of Nations*. Chapel Hill: University of North Carolina Press, 1988.
```
