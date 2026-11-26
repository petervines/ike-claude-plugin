---
name: make-deck
description: Make a slide deck or presentation from an ike research study, with every fact and quotation taken from ike and cited. Use when asked for a presentation, deck or slides from an ike study.
---

# Make a deck from an ike study

Make the deck as a **Slides** artifact. Build a .pptx file with code only if the user asks for a file.

Read `references/fact-rule.md` first and follow it throughout. Over MCP, load it with `get_skill("make-deck", reference="fact-rule")`.

## How to work

1. **Find the argument.** Read the overview, the user's notes and the chronology. Decide the one thing this deck argues. If the user gave a thesis or an audience, use theirs.
2. **Show the outline first.** Post a one-line thesis and a numbered list of slide titles in the chat, then carry on building without waiting, unless the user asked to approve the outline.
3. **Gather evidence for each claim slide.** Call `get_evidence` once per claim, with the claim as written on the slide. Read each passage and judge whether it supports, contradicts or only mentions the claim. Use `search_documents` only to fill a gap the evidence leaves: vary the wording, try `mode: "bm25"` for a name or exact phrase, and use `names` to follow a person or place. Do not rank by score.
4. **Find the pictures that carry a slide.** Where a source map or plate would carry a slide, look for it with `list_document_figures` (`document`, or `query`), then call `get_figure` to see it and check it against its caption.
5. **Build the slides.**

## Slide rules

- A claim slide's title is the claim, as a sentence. Not a topic label.
- At most 40 words of body text and one quotation of at most 35 words per slide.
- Each claim slide has a citation footer: the short citation, linked. Put the full `citation_text` in the speaker notes: a default search returns only `citation_short_text`, so pass `response_format: "detailed"` to `search_documents` for the passages you cite.
- Each slide's speaker notes carry its ledger rows: every quotation, number and claim on the slide, with its source.
- A chart slide is drawn from ike's counts only. Give it a unit line, for example "passages per month; 7,145 of 7,174 dated".
- Include one slide on what the sources do not cover or cannot show.
- Close with a sources slide listing every document cited.
- A source figure goes on a slide only from `get_figure`. Download its `url` with the code tool and upload the bytes into the deck; never put the URL itself on a slide. The figure's caption cites its `citation_link`. When `reproducible` is false, describe the figure and cite it, but do not place it.
- No stock images, no generated images, no decorative charts.

## Design

You choose the layout, type and pacing. Aim for a deck a historian would present to a supervisor: restrained, legible from the back of a room, evidence forward. Vary the slide forms: claim with quotation, chart, comparison, timeline.

## Finish

Run the fact rule's closing sequence: `verify_citations` on the ledger, then `register_output` with `kind="deck"`. The ledger lives in the speaker notes and the sources slide.
