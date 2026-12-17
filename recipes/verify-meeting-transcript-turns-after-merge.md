# Verify meeting transcript turns after a merge

A successful merge can still leave you with an incomplete transcript. Check that each source meeting's words survived before sending minutes or regenerating a summary.

[Screenpipe #8246](https://github.com/screenpipe/screenpipe/issues/8246) reports that a synthetic three-meeting test retained only one of four turns after merging. It is a report about a specific implementation, not evidence that every installation or editor behaves the same way. The checklist below is a separate handoff example.

## Make a small before-and-after manifest

Save an authorized per-meeting export first. Keep the recording references and speaker labels alongside it. In a disposable copy, start with three short meetings:

| Source meeting / stream / item | Text to check after merge |
| --- | --- |
| A / remote / 0 | Review the current plan. |
| B / remote / 0 | Wait until the second recording is reviewed. |
| C / remote / 0 | Move the handoff to Monday. |
| C / mic / 0 | I'll update the ticket. |

All four rows use item `0` because the IDs are local to each stream in this example. Match on source meeting, stream, and item ID together, not item ID alone. If a merged export doesn't retain those fields, compare the original text, speaker, and source recording location. Mark ambiguous matches as unverified rather than guessing.

1. Compare expected and observed turns per source: A **1/1**, B **1/1**, C **2/2**. One surviving turn is **1/4**, even if there is only one merged meeting in the UI as expected.
2. Spot-check the objection, decision and owner confirmation in the transcript itself. A plausible summary or successful status does not confirm they survived.
3. If merging shifts timestamps, compare them against the destination's actual timeline or play back the linked source; do not require absolute source timecodes to stay unchanged when they have deliberately been rebased.
4. If anything is missing, stop the handoff. Return to the authorized per-meeting exports or recordings. Rebuild the summary only once the missing material has been reconciled. Do not retry a potentially destructive merge against the only copy.

This is a synthetic example, not a Screenpipe fix or live test. TubeText can be a separate transcription input when you have an authorized recording; it cannot restore rows erased by another product. If approved exports already contain the missing turns, use them before paying for new transcription.
