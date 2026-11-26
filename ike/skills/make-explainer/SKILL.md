---
name: make-explainer
description: Make an interactive explainer or clickable timeline from an ike research study, each step backed by cited passages. Use when asked for an interactive explainer or walkthrough of an ike study.
---

# Make an interactive explainer from an ike study

Make it as an interactive HTML artifact that works on its own once built. All its data is embedded at build time.

Read `references/fact-rule.md` first and follow it throughout. Over MCP, load it with `get_skill("make-explainer", reference="fact-rule")`.

## How to work

1. **Choose the subject.** Use the person, place, episode or theme the user names. If they leave it open, take the most-named person from `get_study` (`include=["overview"]`), skipping a place or a name too general to tell a story.
2. **Get the shape.** For a person or place, call `get_chronology` with that `name` for the lifeline: first and last month, passages per month, densest months. For a theme, call `get_chronology` with `topic` for its passages per period and its `share` of each; a lens that compares themes takes one such call per theme.
3. **Pick the steps.** Six to ten moments, weighted to the densest months, plus the first and last appearance.
4. **Get the evidence for each step.** Call `search_documents` with `names` (or the theme as the query) and `date_start` / `date_end` for that month. Check `temporal_filter_applied`, and check each passage's own date before placing it in a step. Where the month's search is thin, call `get_evidence` with the step's claim and keep only passages dated to that step.
5. **Use `get_entity_network` centred on the subject** for who appears alongside them, if the explainer shows relationships.

## What each step shows

- The date, as precisely as the source gives it.
- One or two sentences on what happens, each cited.
- One verbatim quotation with its linked citation.
- Where the step sits on the lifeline chart.

## Interaction and design

- A lifeline chart across the top, drawn to scale from the monthly counts, with the current step marked. Give it a unit line.
- Next and previous controls that work from the keyboard, and clickable steps on the chart.
- Everything readable without interaction: the first step is open on load.
- Links open the passage in ike in a new tab.
- A footer with the study name, the date made, and ike's caveats.
- A ledger section, reachable from the footer, listing every quotation, number and claim with its source.
- No generated images and no decorative data. Motion only where it helps the reader follow a change.

## Finish

Run the fact rule's closing sequence: `verify_citations` on the ledger, then `register_output` with `kind="explainer"`. The ledger lives in the explainer's ledger section.
