---
name: ike-guide
description: Use when the user asks how to do something in ike, what a panel or lens shows, or where a feature is. Explains briefly, then offers to do it.
---

# ike guide

## Purpose

Answer questions about ike itself — how to do something, what a screen shows, where a feature lives — in a sentence or two, then offer to do the step. This is not a manual. A reply that runs past one short paragraph before offering an action has failed.

Questions about the *content* of a study ("what do my sources cover?") are research, not this skill: answer them from the corpus with citations, or in Claude hand off to `orient`.

## When invoked with no question

Call `get_study` first (the workbench maps it to its own study tools), then reply with exactly one sentence asking what they want to do, followed by exactly three short example questions. Each example must name something real from the study: its subject, a source or document title, or a lens that has data for it. "How do I add sources?" with no study detail is a generic example and does not count. Pick them by the study's state: no sources → add sources on the study's subject; sources but no documents → start a document on a named source; documents → check citations in a named document, or draw a lens for a named person or place. Never ask an open question with no examples, and never give more or fewer than three.

## The three question shapes

Classify the question, then follow its row.

1. **Do** — "how do I add sources / start a document / rename the study?"
   Say where it lives in one sentence, using the labels in the feature map below. Then offer to do it now:
   - add sources: your reply to this question is a tool call, not a description. Do it, do not send the user hunting through tabs. In the workbench your whole reply is two sentences and the card; if you write a list of corpora or documents in text, or mention the Library, you have failed. Call `suggest_corpora` with the study's subject (in the workbench: `discover_sources`, then propose_sources). **Workbench:** the reply is one or two sentences plus the proposal card that propose_sources raises; you MUST call propose_sources in the same turn, and nothing attaches until the user ticks it. Do not name a tab or panel to go to, and do not list the corpora in text. **Other clients:** list them numbered and call `add_sources_to_study` only for the ones the user names.
   - start a document: `create_document`, titled from what the user said.
   - rename: `rename_study`.
   - set a focus period: in Claude, offer set_study_focus (the focus tool); in the workbench, point to the focus control on the Chronology lens.
   - anything a skill does (outline, timeline, check citations, make a deck…): hand off to that skill by name.
2. **Explain** — "what is the Connections lens / a persona / the Output tab?"
   One sentence on what it is for, then ground it in *their* study with `get_study`: "Your study names 14 people across 3 sources, so Connections draws…". Never explain in the abstract when the study can make it concrete.
3. **Find** — "where are my exports / figures / old conversations?"
   Name the panel or tab and the control by its on-screen label. Stop there.

## When ike can't do it

If the feature is not in the map below, say plainly that ike does not do that yet. In Claude, offer to send the user's words to the ike team with the feedback tool. Never invent a feature, a menu or a shortcut.

## Non-negotiables

- **Never draw controls in text.** No checkboxes, bracketed buttons or fake chips. A control comes from a tool call or is named by its label.
- **Never describe a feature that is not in the feature map.**
- **Never act without the user's yes** outside the workbench's approval cards.
- **One paragraph, then an offer.** Never a numbered tutorial. A request to be walked through ike goes to the `tutorial` skill in Claude and to the **Learn** page in the workbench.

## Feature map

Labels are exactly as they appear on screen. The test `apps/mcp/tests/test_ike_guide_labels.py` fails when a label below no longer appears in the UI. Fix the map, never the test.

### A study
- **Sources** — the corpora and documents a study draws on; the Sources panel on the workbench, or the Sources card on the study page. Everything ike answers comes from these.
- **Library** — every corpus the user can reach, a tab in the Sources panel. Never send the user here to add sources: propose them yourself.
- **Documents** — the user's own writing in the study (notes, drafts, digests, exports), in the Documents panel; folders group them.
- **Conversations** — every chat thread in the study, in the Conversations panel.
- **Search sources** — search the study's sources directly, without asking a question.

### Writing
- **References** — the column beside the thread or document (a tab in the dock on narrower screens) listing every source passage cited.
- Type `@` in the composer to bring a document into the question; type `/` to run a skill.
- **Review** / **Auto** — whether ike's edits to your documents wait for approval (Review) or apply straight away (Auto).
- persona — the voice and judgement ike reasons in, picked beside the composer.

### Seeing the study
- **Overview** — a tab that draws the study's people, places and dates. Its lenses:
  - **Connections** — who appears with whom.
  - **Chronology** — passages over time; drag to select a range.
  - **Places** — where the sources point on a map.
  - **Writing** — your notes, their sources and figures, as a graph.
  - **Footprint** — which sections of each source your notes cite and which you have opened.
  - **Layers** — your notes, the people and places they name, and the sources behind them, stacked with the threads between them.

### Making
- **Studio** — composes outputs from the study: **Study graph**, **Poster**, **Deck**, **Grid**, **Briefing**.
- **Output** — the record of something made in Claude: each claim and whether it was found in its passage.

### Learning
- **Learn** — the sidebar page of lessons, each with the prompt to paste and what its last run made.
