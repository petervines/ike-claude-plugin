---
name: make-briefing
description: Write a briefing, report, study guide, chronology report or FAQ from an ike research study, every claim cited. Use when asked for a document or write-up from an ike study.
---

# Make a briefing from an ike study

Make the document as a **Docs** artifact. Build a .docx file with code only if the user asks for a file.

Read `references/fact-rule.md` first and follow it throughout. Over MCP, load it with `get_skill("make-briefing", reference="fact-rule")`.

## Templates

Use the one the user names. Default to the first.

- **State of the question**: what the sources establish, where they disagree, what remains open.
- **Study guide**: the main people, places and events, key passages to read first, and questions to pursue.
- **Chronology report**: what happened when, in order, with the density of the record over time from `get_chronology`.
- **FAQ**: eight to twelve questions a newcomer would ask, each answered from the sources.

## How to work

1. Read the overview, the user's notes and the list of sources. Plan the sections.
2. For each section, call `get_evidence` with the section's main claim first. Read each passage and judge whether it supports, contradicts or only mentions the claim. Then search further only where the section needs more: rephrase, scope to a single document with `documents`, and follow names with `names`. Use `read_document` (`part="toc"`) and `read_document` (`part="section"`) when a whole chapter or dated entry is the evidence.
3. Write in plain academic prose.

## Writing rules

- Every sentence that states something from the sources carries its citation in that sentence, as a linked short citation.
- When a claim rests on two passages, cite both.
- Keep a source's hedges. If it says "possibly", so do you.
- Where sources disagree, set out each side with its citation. Do not pick one silently.
- Mark your own synthesis as such: "inferring from [A] and [B]".
- Include a short section on limits: what the sources do not cover, how much is undated, any source still indexing.
- End the document with a "Sources and evidence" appendix: the list of sources cited, then the ledger.
- Respect the length asked for. Default to about 1,200 words.

## Finish

Run the fact rule's closing sequence: `verify_citations` on the ledger, then `register_output` with `kind="briefing"`. The ledger lives in the "Sources and evidence" appendix.
