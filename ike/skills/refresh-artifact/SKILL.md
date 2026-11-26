---
name: refresh-artifact
description: Refresh an output made from an ike study against the study as it is now, unattended. Re-fetches its counts and re-checks its quotations only when the study has moved. Use as a scheduled task.
---

# Refresh an output made from an ike study

This runs with no user present, as a scheduled task. Ask no questions. When something is unclear, take the safe path: change nothing in that part and say so in the report.

Read `references/fact-rule.md` first. Over MCP, load it with `get_skill("refresh-artifact", reference="fact-rule")`. Its rules for numbers, quotations, citations and tool failures apply.

## Inputs

- The study (its slug).
- The output: its `url`, or the ike record link it was registered under.

Nothing else. Do not ask for more.

## Steps

1. **Open the output.** Read from its ledger the time it was made (an ISO datetime, UTC), the ike record link and the `url` it was registered under. A dashboard's top line reads "As of <ISO datetime, UTC>. Static snapshot."; that time is the one to use. If the output cannot be opened, or carries no such time, report that and stop. Change nothing.
2. **Ask ike what moved.** Call `get_study_changes` with the study and that time as `since`. While `has_more` is true, call again with the last item's `at` as `since`.
3. **Decide whether anything moved.** An `output_registered` or `output_updated` item never counts, whether it is this output's or another's: registering an output changes no source, count or entity. Only a `sources_added`, `sources_removed`, `focus_changed`, `entities_merged` or `source_reprocessed` item, or a `stale_citations` above 0, is movement. If there is none, change nothing and report "nothing moved since <time>".
4. **Re-fetch only the counts the output shows.** Call again the same tools the output's ledger names for its numbers, with the same arguments, and put the new figures in place. Label any figure you could not re-fetch with the date it was first fetched.
5. **Re-check the quotations.** Call `verify_citations` on every quotation row in the ledger (`{quote, citation_link}`). Correct a `quote_differs` quote to its `nearest`. Drop a claim whose passage is not found or not accessible, and its ledger row.
6. **Update the snapshot time** to now (ISO datetime, UTC), in the output and in its ledger.
7. **Register the refresh.** Call `register_output` with the study, the same `kind`, the same title, the remaining quotation rows as `ledger`, and the same `url`. The same `url` replaces the record rather than adding one. If the output has no `url`, do not register it: every call without one adds a new record. Say so in the report.

## Rules

- Add no new claims, sections, panels or slides. A refresh updates what is there.
- A read that fails follows the fact rule's failure rule. The report lists each part not refreshed.
- Anything you wanted from ike and could not get goes to `submit_feedback` (`kind="missing"`, the tool named when there is one, `study`), one call per item.

## Report

End with a short report in place of the fact rule's chat line:

- what changed in the study since the output was made (the kinds of change and how many of each, and `stale_citations`), or "nothing moved since <time>"
- what was updated: counts, corrected quotations, dropped claims, the new snapshot time
- what could not be refreshed, and why
- whether it was registered, with the record link, or the reason not
- how many feedback items were sent
