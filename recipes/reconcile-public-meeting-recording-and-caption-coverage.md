# Reconcile public meeting recordings and caption coverage

A channel's upload count is not a reliable count of meetings. Start with the official agenda or minutes, match each in-scope meeting to the actual recording, and track captions as a separate step.

## Synthetic fixture

This fictional board has five held meetings in the agreed date range. The agenda inventory and video catalog were reviewed on the same fictional observation date.

| Official meeting | Source recording | Caption status |
| --- | --- | --- |
| A-01 | Video V-31 | Reviewed text, timestamp confirmed in audio |
| A-02 | Video V-32 | Official source says captions disabled |
| A-03 | None found | No verified recording, not “captions missing” |
| A-04 | Videos V-33 and V-34, parts 1 and 2 | Part 1 reviewed; part 2 temporarily unavailable |
| A-05 | Video V-35 | Reviewed text, timestamp confirmed in audio |

Exclude V-36, a promotional clip, from the meeting denominator. That gives **4/5 meetings with a verified recording**, **2/4 recorded meetings with all parts reviewed**, and **2/5 in-scope meetings with full verified caption coverage**. If part-level coverage matters, report it separately: **3/5 verified recording parts have reviewed captions**. Don't turn temporarily unavailable into structurally disabled, or count a multipart meeting twice.

## Carry the evidence into the output

1. **Set the denominator first.** Write the jurisdiction, eligible meeting types, date range and snapshot date. Distinguish held meetings from scheduled or canceled items. Match the title, date and official source IDs; note reused uploads, excerpts and multiple parts without inferring a match by keywords alone.
2. **Store explicit states.** Separate no recording found, disabled caption track, transient access failure, partial coverage, and verified transcription. Recheck permitted source data for transient cases, but do not bypass access controls or switch to paid transcription without scope.
3. **Check search hits against the source.** For instance, searching for the full phrase “facility budget” should not match “facility budgeting” unless stemming is intended. Before writing that the board made a decision, listen around the cue in the original recording and distinguish a discussion, a motion and a recorded vote. Link to the right video part and original time; keep the matching excerpt short.
4. **Reconcile before publishing.** Count each eligible meeting once, track evidence gaps separately, and make sure readers can open the cited recording and seek to the relevant statement. Record what's verified rather than assuming all published captions or timestamps are accurate.

[Open Navigator #4333](https://github.com/getcommunityone/open-navigator/issues/4333) requests priority coverage for a class of public meetings and precise video citations; it was open when checked. These numbers and identifiers are fictional. This guide does not claim actual coverage of any board. TubeText can supply transcript material for supported sources; it does not supply a complete meeting catalog or validate the online record in this example.
