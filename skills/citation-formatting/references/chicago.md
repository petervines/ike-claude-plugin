# Chicago Notes & Bibliography (`chicago`)

## Inline Markers

Place `[^N]` markers in the running text. Rules:

- Place after closing punctuation in most cases: `...as noted by Smith.[^1]`
- Place before an em-dash: `...the outcome[^2]—which proved decisive...`
- Place after a closing quotation mark when citing a direct quote: `"...the primary concern."[^3]`
- Number sequentially through the entire document. Do not restart per chapter or section.

## Footnote Definitions

Define each footnote immediately below the paragraph or at the end of the document, depending on the user's Markdown renderer:

```
[^1]: Author First Last, *Title of Work* (Place: Publisher, Year), page.
```

## Citation Patterns by Source Type

### Book — Single Author

**First (full) reference:**
```
[^N]: Firstname Lastname, *Title of Book* (Place of Publication: Publisher, Year), page.
```
Example:
```
[^1]: Benedict Anderson, *Imagined Communities: Reflections on the Origin and Spread of Nationalism* (London: Verso, 1983), 45.
```

**Shortened form (all subsequent references):**
```
[^N]: Lastname, *Short Title*, page.
```
Example:
```
[^4]: Anderson, *Imagined Communities*, 47.
```

Never use "Ibid." Use the shortened form every time.

### Book — Two Authors

**First reference:**
```
[^N]: Firstname Lastname and Firstname Lastname, *Title* (Place: Publisher, Year), page.
```

**Shortened:**
```
[^N]: Lastname and Lastname, *Short Title*, page.
```

### Book — Three Authors

**First reference:** list all three: `Author One, Author Two, and Author Three, *Title* ...`

**Shortened:** `Lastname, Lastname, and Lastname, *Short Title*, page.`

### Book — Four or More Authors

**First reference:** First author + "et al.":
```
[^N]: Firstname Lastname et al., *Title* (Place: Publisher, Year), page.
```

**Shortened:** `Lastname et al., *Short Title*, page.`

### Journal Article

**First reference:**
```
[^N]: Firstname Lastname, "Article Title," *Journal Name* Volume, no. Issue (Year): page.
```
Example:
```
[^2]: Susan Strange, "The Westfailure System," *Review of International Studies* 25, no. 3 (1999): 345.
```

**Shortened:**
```
[^N]: Lastname, "Short Article Title," page.
```

### Chapter in Edited Volume

**First reference:**
```
[^N]: Firstname Lastname, "Chapter Title," in *Volume Title*, ed. Editor Firstname Lastname (Place: Publisher, Year), page.
```

Multiple editors:
```
ed. Firstname Lastname and Firstname Lastname
```
or for three+:
```
eds. Firstname Lastname, Firstname Lastname, and Firstname Lastname
```

**Shortened:**
```
[^N]: Lastname, "Short Chapter Title," page.
```

### Edited Volume (citing the volume itself)

**First reference:**
```
[^N]: Firstname Lastname, ed., *Title of Volume* (Place: Publisher, Year), page.
```

Multiple editors:
```
[^N]: Firstname Lastname and Firstname Lastname, eds., *Title* (Place: Publisher, Year), page.
```

**Shortened:** `Lastname, ed., *Short Title*, page.`

### Translated Work

**First reference:**
```
[^N]: Firstname Lastname, *Title*, trans. Translator Name (Place: Publisher, Year), page.
```

### Reprint or New Edition

**First reference:**
```
[^N]: Firstname Lastname, *Title*, 2nd ed. (Place: Publisher, Year), page.
```

Or for a reprint with original date:
```
[^N]: Firstname Lastname, *Title* (Place: Publisher, OriginalYear; repr., Place: Publisher, ReprintYear), page.
```

### Online-Only Source

Prefer DOI over URL. If no stable identifier, include access date.

**With DOI:**
```
[^N]: Firstname Lastname, "Article Title," *Journal* Volume, no. Issue (Year): page. https://doi.org/10.XXXX/XXXXX.
```

**With URL:**
```
[^N]: Firstname Lastname, "Page Title," *Site Name*, Month Day, Year, accessed Month Day, Year, https://example.com/path.
```

## Subsequent Reference Rules

- Use the shortened form from the first reference forward — never "Ibid."
- Shortened form for books: Lastname, *Two–Three Key Words*, page.
- Shortened form for articles: Lastname, "Two–Three Key Words," page.
- If citing two works by the same author, always include the short title to disambiguate.

## Bibliography Format

The bibliography appears at the end of the document and is split into two sections:

**Primary Sources** — corpus documents (verified via MCP tools). List alphabetically by author surname.

**Secondary Sources** — manually supplied references. List alphabetically by author surname.

Bibliography entries invert the first author's name and omit the specific page cited (full page range for articles):

**Book:**
```
Lastname, Firstname. *Title of Book*. Place of Publication: Publisher, Year. [View](<viewer_url>)
```

**Journal article:**
```
Lastname, Firstname. "Article Title." *Journal Name* Volume, no. Issue (Year): first–last page.
```

**Chapter in edited volume:**
```
Lastname, Firstname. "Chapter Title." In *Volume Title*, edited by Firstname Lastname, first–last page. Place: Publisher, Year.
```

**Multiple authors in bibliography:** Only the first author's name is inverted. Subsequent authors appear in normal order: `Lastname, Firstname, and Firstname Lastname.`

Viewer links apply only to verified corpus sources.
