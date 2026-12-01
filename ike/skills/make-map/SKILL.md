---
name: make-map
description: Make a map of the places an ike study's sources name, on period maps where ike holds them. Use when asked to map, plot or show where something happened.
---

# Make a map of the places an ike study's sources name

ike draws the map; you supply the places, each from a passage that names it. Never place a point from your own knowledge of geography.

Read `references/fact-rule.md` first and follow it throughout. Over MCP, load it with `get_skill("make-map", reference="fact-rule")`.

## How to work

1. **Look for the source's own maps.** Call `list_document_figures` with `study` and `figure_type="map"`, adding `query` for the subject. Look at a likely one with `get_figure`. A printed map of the event is evidence: show it and cite its `citation_link`.
2. **Find the places in passages.** Use `search_documents` in the study. Take each place from a passage that names it, and keep that passage's `citation_link` and the words naming the place.
3. **Ask ike to draw it.** Call `get_map` with a `title` and one mention per place: `name`, `citation_link`, `quote`. Supply no coordinates. Never plot the `lat`/`lng` from `list_index_entities` or `get_entity_network`: those are one point for the whole study and can belong to a different place of the same name.
4. **Say what was not placed**, using each `unplaced` entry's `explanation`, and relay `notes`. Do not retry the same names.
5. **Add your own layer** only from what a passage states (a front line, an arrow of advance), positioned with `georeference` and each mark's `x`, `y`. Cite it in the ledger.
6. **Put it in an artifact** by downloading `url` with the code tool and publishing the bytes. Never use the URL itself. Print `credit_line` under the map, always.
7. For ground with nothing placed on it, call `get_map` with `extent` and `date`.

## Finish

Run the fact rule's closing sequence: `verify_citations` on the ledger, then `register_output` with `kind="infographic"`. `register_output` has no map kind, so `infographic` is the closest. The ledger keeps one row per place and per layer you added, with its passage.
