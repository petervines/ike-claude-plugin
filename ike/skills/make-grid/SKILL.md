---
name: make-grid
description: Make a spreadsheet of sources against questions from an ike research study, each cell a short cited answer. Use when asked for a spreadsheet, grid or comparison table of ike sources.
---

# Make a sources × questions grid from an ike study

Make the grid as a **Sheets** artifact. If Sheets is not available, build an .xlsx file. Say which you used.

Read `references/fact-rule.md` first and follow it throughout. Over MCP, load it with `get_skill("make-grid", reference="fact-rule")`.

## How to work

1. **Rows are sources.** Take the study's sources from `get_study` (`include=["sources"]`). If the user named sources, use those.
2. **Columns are the user's questions.** If they gave none, propose four and carry on.
3. **Size check.** If sources × questions is more than 60 cells, tell the user, fill the first 60 by source order, and say which rows are left.
4. **Fill the grid with `search_many`.** Call it with `study`, the questions as `queries` and the sources as `documents`. If the grid is larger than one call allows (the tool description states the limits), split it into several calls and follow `continue_with` until no cell is `not_run`.
5. **Build every found cell from the passages returned for that cell.** Do not re-search a found cell with `search_documents` to confirm it. A cell answers only from its own passages; never carry evidence across from another source's row.
6. **Re-search only empty cells.** For a cell whose status is `none`, or whose passages plainly do not answer the question, search once more with a rephrased query via `search_documents` scoped to that one source. If it is still empty, the cell is exactly `No evidence found`. Never report a `not_run` cell as no evidence.

## Layout

- First columns: source title, author, date or coverage, type.
- For each question, two columns: the answer, at most 30 words, and its source, the short citation linked to the passage.
- Freeze the header row and the title column.
- Add a second sheet named "Ledger" with the fact rule's ledger columns: one row per filled cell, where it appears (the cell), its kind, the verbatim passage text the answer rests on, and the source linked to the passage.
- Add a third sheet named "Notes" with the study name, the date made, the counts of filled and "No evidence found" cells, the tally of ike calls, and ike's caveats. The tally counts the `search_many` calls plus any re-searches, the `not_run` cells followed up, and the elapsed steps. The fact rule's chat line does not cover these, so report the tally at the end too. The user is measuring this.

## Rules for cells

- An answer is a finding, not a description of the passage. "Opposed the offensive until June", not "discusses the offensive".
- Put quoted words in quotation marks, verbatim.
- Do not guess from the source's title or type.

## Finish

Run the fact rule's closing sequence: `verify_citations` on the ledger, then `register_output` with `kind="grid"`. The ledger lives on the "Ledger" sheet; report the call tally from the "Notes" sheet beside the chat line.
