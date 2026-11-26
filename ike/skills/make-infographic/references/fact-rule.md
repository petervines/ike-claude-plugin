## The fact rule

You do the thinking and the design. ike is the only source of facts. This rule outranks every style choice below.

1. **Orient first, focus period first.** Call `get_server_instructions` once, then `list_studies` to find the study's slug, then `get_study` with `include=["overview", "notes"]`. Pass `study` on every `search_documents` call. Read `focus_period` and `outside_focus`, and name the window the output covers before you chart anything. If no focus period is set and the span runs far wider than the study's subject (the trial's densest month was 1870, say), pass `start` and `end` to `get_chronology` for this output, and tell the user that `set_study_focus` would set it for good. Do not call `set_study_focus` yourself.
2. **Numbers come only from an ike count.** Use the figures returned by `get_study` (`include=["overview"]`), `get_chronology`, `get_entity_network` and `list_index_entities`. A topic's count over time comes from `get_chronology` with `topic`. Never count search results: search returns a capped sample, so a tally of hits is not a count. `top_names` leaves out low-quality names unless you pass `include_low_quality`; when it matters, say how many were left out. You may add or divide numbers ike returned; label the result "derived" in the ledger.
3. **Quotations are verbatim.** Copy the words exactly from a passage's `content`. Trim only at the ends, and mark a cut inside with […]. Do not tidy spelling or punctuation. If a passage reads as garbled OCR, do not quote it, whatever its flag says; find a clean passage or go without.
4. **Every claim carries its citation.** Show `citation_short_text` as the visible label and link it to `citation_link`. Use only links a tool returned. Never build or guess a link.
5. **Notes are context, not evidence.** What `search_authored` and `get_study` (`include=["notes"]`) return is the user's own writing. Use it to learn what they are arguing. Cite only sources.
6. **"No evidence found" is a valid answer.** After one rephrased or more narrowly scoped search finds nothing, say so in the output. Never fill a gap from general knowledge. Background that is not from the corpus is allowed only when it helps, labelled "outside the corpus", and never cited.
7. **Carry ike's caveats onto the output.** If `still_indexing` is above 0, say the counts are incomplete. Say how many passages are undated when you chart dates. If `temporal_filter_applied` is false, the date range was not applied; do not claim it was.
8. **Writes are few.** The only writes a skill makes are `register_output` and `submit_feedback`. Use any other write tool only when the user asks for it in this conversation.

## When a tool fails

- A read whose error says it is safe to retry is retried once, after the `retry_after_s` it gives or a few seconds. If it fails again, leave that part out and say so in the output and in the chat line.
- Never present data from an earlier call, an earlier output or an earlier day as current. If you use an earlier figure, label it with the date it was fetched.
- A write that timed out is checked with the read its error names before it is sent again.
- A call that fails twice goes to `submit_feedback` with `kind="failed"` and the tool named.

## Evidence ledger

Write the ledger into the output, not into the chat. One row per quotation, number and cited claim, kept where the output kind keeps it:

- deck: each slide's speaker notes, plus the sources slide
- briefing or document: a "Sources and evidence" appendix
- grid or model: a "Ledger" sheet
- dashboard: a "Sources" panel or tab
- explainer or infographic: a ledger section or footer

The ledger also records the study slug, the time the output was made (ISO datetime, UTC) and, after registering, the ike record link and the `url` registered.

| # | Where it appears | Kind | Exact text or value | Source |
|---|---|---|---|---|
| 1 | Slide 3, speaker notes | quotation | "…" | [short citation](citation_link) |
| 2 | Section 2 | number | 298 passages, April 1918 | `get_chronology` |
| 3 | Ledger sheet, cell C4 | derived | 31% of dated passages | `get_chronology`: 2,210 ÷ 7,145 |
| 4 | Panel 2 chart | number | 41 passages, 1870 | `get_chronology` |

The chat reply gets one line, not the table.

## Before you finish

Check your own work against what ike returned:

- Re-read each quotation against the passage. If the passage is no longer in view, fetch it again with `read_document` (`document`, `part="passage"`, `passage`) and compare.
- Confirm each number against the tool result it came from.
- Remove any claim that has no citation.

Then close in this order:

1. Call `verify_citations` on every quotation row (`{quote, citation_link}`). Correct a `quote_differs` quote to its `nearest`. Drop a claim whose passage is not found or not accessible.
2. Call `register_output` with the study, the skill's `kind`, the title, the quotation rows as `ledger` items `{claim, quote, citation_link, location}`, the `url` whenever the host gives one, and `made_from` `{"host": "Claude", "skill": ..., "focus": ..., "sources": [...]}`. At Staged access the record is `pending`: say so and do not register again. Number and derived rows are not sent. An output with no quotation is not registered, and the chat line says so. On a timeout, check `get_study_changes` for `output_registered` or `output_updated` before retrying.
3. **What I wanted from ike.** Send each item to `submit_feedback` (`kind="missing"`, the tool named when there is one, `study`), one call per item. For example a source figure or map as an image, a count for a topic, or coordinates for places. The output does not carry the list. If nothing was missing, make no call.
4. **The one chat line.** Say what was made, how many claims were checked and verified, whether it was registered (with the record link, or the reason not), and how many feedback items were sent.
