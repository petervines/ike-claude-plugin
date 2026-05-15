# MHRA Footnotes (`mhra`)

## Inline Markers

Use the same `[^N]` marker syntax as Chicago. Placement rules are identical (after punctuation, before em-dash).

Number sequentially through the entire document. Do not restart per section.

## Key Differences from Chicago

| Feature | Chicago | MHRA |
|---|---|---|
| Page prefix in footnotes | no prefix: `45` | `p. 45` / `pp. 45–47` |
| Article/chapter titles | "double quotes" | 'single quotes' |
| Editor credit | `ed.` / `eds.` | `ed. by` |
| 4+ authors | `et al.` | `and others` |
| Page range in footnote | specific page only | full range then specific: `pp. 40–60 (p. 45)` |

## Footnote Patterns by Source Type

### Book — Single Author

**First reference:**
```
[^N]: Firstname Lastname, *Title of Book* (Place: Publisher, Year), p. page.
```
Example:
```
[^1]: Benedict Anderson, *Imagined Communities: Reflections on the Origin and Spread of Nationalism* (London: Verso, 1983), p. 45.
```

**Shortened form:**
```
[^N]: Lastname, *Short Title*, p. page.
```

If the author has only one work cited, the short title may be omitted entirely after the first reference:
```
[^N]: Lastname, p. page.
```

### Book — Multiple Authors

**Two authors:** `Firstname Lastname and Firstname Lastname`

**Three authors:** `Firstname Lastname, Firstname Lastname, and Firstname Lastname`

**Four or more authors:** `Firstname Lastname and others`

### Journal Article

**First reference:**
```
[^N]: Firstname Lastname, 'Article Title', *Journal Name*, Volume (Year), pp. first–last (p. cited).
```
Example:
```
[^2]: Susan Strange, 'The Westfailure System', *Review of International Studies*, 25 (1999), pp. 340–354 (p. 345).
```

**Shortened:**
```
[^N]: Lastname, 'Short Article Title', p. page.
```

### Chapter in Edited Volume

**First reference:**
```
[^N]: Firstname Lastname, 'Chapter Title', in *Volume Title*, ed. by Firstname Lastname (Place: Publisher, Year), pp. first–last (p. cited).
```

Multiple editors: `ed. by Firstname Lastname and Firstname Lastname`

**Shortened:** `Lastname, 'Short Chapter Title', p. page.`

## Subsequent Reference Rules

- Never use "Ibid."
- Use the shortened form (author + short title + page) for every repeat reference.
- If the author has only a single work cited in the document, the short title may be dropped after the first footnote.

## Bibliography

Title the section **Bibliography**. Arrange entries alphabetically by author surname. Do not split into Primary / Secondary Sources.

Bibliography entries differ from footnotes:
- First author name is inverted.
- Use `ed. by` for editors.
- No specific page cited (full page range for articles and chapters).

**Book:**
```
Lastname, Firstname, *Title of Book* (Place: Publisher, Year) [View](<viewer_url>)
```

**Journal article:**
```
Lastname, Firstname, 'Article Title', *Journal Name*, Volume (Year), pp. first–last
```

**Chapter:**
```
Lastname, Firstname, 'Chapter Title', in *Volume Title*, ed. by Firstname Lastname (Place: Publisher, Year), pp. first–last
```

**Edited volume:**
```
Lastname, Firstname, ed. by, *Title* (Place: Publisher, Year)
```

Viewer links appear only for verified corpus entries.
