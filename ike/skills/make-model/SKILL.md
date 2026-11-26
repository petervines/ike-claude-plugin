---
name: make-model
description: Make a spreadsheet of the figures in an ike study's sources, such as casualties, losses or strengths, each figure cited. Use when asked for a model, a table of figures or numbers from ike sources.
---

# Make a spreadsheet of figures from an ike study

Make the model as a **Sheets** artifact. If Sheets is not available, build an .xlsx file. Say which you used.

Read `references/fact-rule.md` first and follow it throughout. Over MCP, load it with `get_skill("make-model", reference="fact-rule")`.

## How to work

1. **Settle the measures.** Take the measures from the user (killed, wounded, missing, strength, tonnage). If they gave none, propose three from the study's subject and carry on.
2. **Find printed tables first.** For each likely source, call `list_document_tables` to see its tables, then read the ones that hold a measure with `get_table`. Copy cells as printed, OCR errors kept.
3. **When a table has no rows.** If `get_table` returns `rows` as null, read the table's picture with `get_figure` and copy the figure from it. Say in that row's note that it was read from the picture.
4. **Then find figures in prose.** Use `get_evidence` with a claim such as "casualties at Loos, September 1915", or `search_documents` scoped with `study`, to find figures written into the text. Take the figure from the passage's own words.
5. **A blank stays blank.** If a measure has no figure for a period after one rephrased search, leave the value empty and write "No evidence found" in the row. Never fill it from general knowledge or from a neighbouring period.

## Layout

- The first sheet holds the figures, one row per figure, with these columns: measure, value as printed, unit, scope (who and where it counts), period, source, the verbatim passage or table cell, and the link (the short citation linked to the passage).
- Keep the value as the source prints it ("1,247", "about 2,000"). Do not round or convert it.
- When different sources give a figure for the same measure, scope and period, put their rows side by side and state the disagreement in a note ("Source A gives 1,247; Source B gives 1,302"). Never average them away or pick one silently.
- A total, difference or rate you compute goes in its own row, labelled "derived", with its formula in the note ("sum of rows 4 to 7", "row 3 ÷ row 9").
- Freeze the header row.
- Add a second sheet named "Ledger" with the fact rule's ledger columns: one row per figure, where it appears (the cell), its kind (quotation, number or derived), the exact text or value, and the source linked to the passage.
- Add a third sheet named "Notes" with the study name, the time made (ISO datetime, UTC), the measures covered, and ike's caveats: tables read from a picture, cells that look garbled, sources still indexing.

## Rules for figures

- A figure is only as good as its scope. Write who it counts and where ("2nd Battalion, front line trenches"), as the source says it.
- Do not add figures with different scopes or periods into one total.
- Quote the passage or cell verbatim. If it reads as garbled OCR, check it against the picture with `get_figure`, or leave it out and say why.

## Finish

Run the fact rule's closing sequence: `verify_citations` on the ledger, then `register_output` with `kind="other"`. Its `made_from` names `make-model` as the skill, so the record says what kind of output this is. The ledger lives on the "Ledger" sheet.
