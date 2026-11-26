---
name: orient
description: Orient in an ike research study in chat - what its sources hold and over what span, the focus period, the gaps, corpora worth adding and first questions. Use when starting work in an ike study.
---

# Orient in an ike study

This is the first five minutes with a study. The answer is a short orientation in chat. Make no artifact.

Read `references/fact-rule.md` first. Over MCP, load it with `get_skill("orient", reference="fact-rule")`. Keep its rules for numbers, citations, tool failures and feedback. Its evidence ledger and its closing sequence do not apply here: orient makes no artifact and registers nothing.

## Data to fetch

1. Find the study's slug with `list_studies` if the user gave a name.
2. Call `get_study` with `include=["overview", "sources", "notes", "health"]`.
3. Call `get_chronology` for the shape of the record. When the span runs over several years, pass granularity=year.
4. Call `suggest_corpora` with the study's slug as `study`, and its description, or its title when it has none, as `query`.

No searching is needed. Quote a passage only if one makes a gap concrete, and cite it.

## The orientation

Keep it short: a few plain paragraphs and lists, not a report.

1. **What the sources hold.** The corpora and pinned documents, how many passages, and the span from first to last dated month. Name the densest period.
2. **The window.** If a focus period is set, name it and what lies outside it. If none is set and the span runs far wider than the study's subject, suggest a window and offer to set it with `set_study_focus`. Call it only when the user says so.
3. **The gaps.** Say each that applies:
   - names in `missing`: the most-named people and places no note mentions yet, each linked with the `url` returned beside it
   - the undated share of passages, from `get_chronology`
   - sources still indexing, when `still_indexing` is above 0, so the counts are incomplete
   - each health finding, with its count
   - how many low-quality names were left out of the lists (`low_quality_left_out`)
4. **Corpora worth adding.** Ask first, then add. Here `add_sources_to_study` takes effect the moment you call it, so there is no chip to catch a source the user does not want. List the suggestions as a short numbered list (name and a one-line reason each) and ask which to add. Call `add_sources_to_study` only for the ones the user names, with the study's slug (use `dry_run` first to preview).
5. **First questions.** Suggest two or three questions to start with, each tied to a gap above ("Who was <name>? The sources name them in <n> passages, and no note mentions them yet"), with the count as returned.

## Rules

- Every number comes from a tool result in this conversation. Use counts as returned.
- Do not call `set_study_focus` or `add_sources_to_study` unless the user asks for it in this conversation.
- If a read fails, follow the fact rule's failure rule and say which part of the orientation is missing.
- Anything you wanted from ike and could not get goes to `submit_feedback` (`kind="missing"`, the tool named when there is one, `study`), one call per item. Say in your last line how many you sent.
