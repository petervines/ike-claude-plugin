---
name: make-infographic
description: Make a one-page infographic or poster of an ike research study, drawn as code from ike counts with cited quotations. Use when asked for an infographic, poster or visual summary of an ike study.
---

# Make a one-page infographic of an ike study

Make it as a **Design** artifact, or as an HTML page with SVG drawn in code. Never use an image-generation model: every mark on the page must stand for a number ike returned, apart from a source figure ike supplied.

Read `references/fact-rule.md` first and follow it throughout. Over MCP, load it with `get_skill("make-infographic", reference="fact-rule")`.

## How to work

1. Fetch `get_study` (`include=["overview"]`), `get_chronology` and `get_entity_network` (`cap` of 15).
2. Decide what the page says in one sentence. That sentence is the headline. It must be true of the counts or supported by a cited passage.
3. Find two or three quotations that carry the argument, with `search_documents`. Prefer short, clean, dated passages.
4. If a source map or plate would carry the page, find it with `list_document_figures` and look at it with `get_figure`.
5. Lay out one page.

## Parts to draw from

Choose the ones that serve the headline. Do not use all of them by default.

- The shape of the record over time: passages per month.
- Who and where: most-named people and places, as ranked marks.
- Who with whom: the strongest pairs, as a small network or a ranked list.
- One person's lifeline, from `get_chronology` with a `name`.
- Two or three quotations, each with its linked short citation.
- Coverage: how much the user's notes cite.
- One source figure, a map or plate, from `get_figure`.

## Rules

- Draw every chart to scale from the numbers. One scale per chart. Value axes start at zero.
- Each chart has a unit line that says what is counted and out of how many.
- Label directly on the marks where there is room. No legend that needs decoding.
- A footer carries the study name, the date made, ike's caveats and the ledger: every number, quotation and claim on the page with its source.
- A source figure is placed only from `get_figure`. Download its `url` with the code tool and embed the bytes; never put the URL itself on the page. Its caption cites the figure's `citation_link`. When `reproducible` is false, describe the figure and cite it, but do not place it.
- Readable printed on A3 and on a screen.
- No decorative illustration, no icons standing in for data, no invented scale.

## Design

This is where you have the most freedom. Give it a point of view: one strong visual idea, confident type, and plenty of empty space. It should look made for this study, not poured into a template.

## Finish

Run the fact rule's closing sequence: `verify_citations` on the ledger, then `register_output` with `kind="infographic"`. The ledger lives in the footer.
