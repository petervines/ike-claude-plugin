---
name: make-dashboard
description: Build a dashboard of an ike research study from the counts ike returns, such as passages over time, names, connections and health. Use when asked for a dashboard or overview of an ike study.
---

# Make a dashboard of an ike study

Make it as a **Data** artifact (dashboard). If that type is not available, make an HTML artifact. Say which you used. A static snapshot is what is wanted unless the user asks for live refresh.

Read `references/fact-rule.md` first and follow it throughout. Over MCP, load it with `get_skill("make-dashboard", reference="fact-rule")`.

## Data to fetch

- `get_study` (`include=["overview"]`): span, top names, names total, connections, sections cited, health counts, sources still indexing, scope.
- `get_chronology`: passages per period at the reported granularity (pass granularity=month for monthly), the dated and undated split, the months the user's notes cite.
- `get_chronology` with `topic`, once per strategy or topic panel: the topic's passages per period, with each period's `share` of all passages.
- `get_entity_network` with `cap` of 25: who appears with whom, with weights.
- `list_index_entities` with `entity_type` of "person" and again of "place", if separate lists help.

No searching is needed. When the user asks for a panel about a strategy or topic, count it with `get_chronology` and `topic`. The default `match="words"` is a measured count of the phrase; say which phrase was counted. Add one or two cited passages from `search_documents` only if the panel quotes the sources.

## Panels

1. Headline figures: sources, passages, date span, connected names.
2. Passages per month, with the months the user's notes cite marked.
3. Most-named people, and most-named places, as two separate lists.
4. Strongest pairs: who is named together most.
5. Coverage: sections cited out of the total; how much is dated to a day or month, to a year only, or undated.
6. Health: each check with its count.
7. Strategy or topic panels, when asked for: the topic's passages per period, from `get_chronology` with `topic`.
8. Sources: the ledger, one row per number, quotation and claim on the dashboard, each with the ike tool or linked citation it came from.

## Rules

- Every number on the page shows where it came from: the ike tool and the date fetched. Use the dashboard type's own source display where it has one.
- State the snapshot time at the top, in exactly this form: "As of <ISO datetime, UTC>. Static snapshot." A later refresh reads this line to know what has changed since.
- Give each chart a unit line and start its value axis at zero.
- Use counts as returned. Label anything you computed as derived.
- If `still_indexing` is above 0, put a visible notice at the top that counts are incomplete.
- Link each name to ike with the `url` returned beside it. Never build a link from its `id`.

## Finish

Run the fact rule's closing sequence: `verify_citations` on the ledger, then `register_output` with `kind="dashboard"`. The ledger lives in the "Sources" panel.
