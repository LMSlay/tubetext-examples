# Find deadlines in long video transcripts without losing the ending

A full transcript can be present even if the next processing step only reads its opening. [Oppwire #23](https://github.com/chethanyadav456/Oppwire/issues/23) reports this exact distinction: the classifier used the first part of the transcript, so a deadline later in the video could be missed. Check the reader's coverage before paying to transcribe the video again.

1. **Confirm the input.** Record the source video revision, its duration if known, the transcript language, and the first and last time ranges with text. A missing caption near the end is not proof of truncated media; the ending could be silent. Review the relevant tail against authorized playback when completeness matters.
2. **Track analyzed windows.** Split the existing timestamped segments into manageable windows and record which ones actually completed. Include the last text-bearing window. Carry adjacent context so a date phrase on the boundary keeps the action or object it applies to. Deduplicate matches on source span, not the normalized date.
3. **Keep the source wording.** Save the quote and its start time beside any normalized date. A calendar date, a relative phrase such as “next Friday,” and several dates with different meanings are different outcomes. Don't infer a date or timezone from the upload day.
4. **Return an honest state.** Use “found,” “not found in scanned text,” or “scan incomplete.” A successful response from the model is not proof it saw the transcript tail. If the tail exists, rerun just the missing analysis windows. If text is missing where someone speaks, check source/caption coverage before choosing how to recover it.

| Synthetic case | Expected output |
| --- | --- |
| Deadline at 44:20; transcript reaches 46:00; scan stops at 12:00 | Scan incomplete |
| “Applications close” and “on 12 June” land across one boundary | One finding with both source spans |
| “Next Friday” has no reliable recording date | Keep quote; normalized date unknown |
| “Registration opens June 1; closes June 10” | Two roles, not two deadlines |
| Every speech-bearing window scanned with no explicit deadline | Not found in scanned text |

[TubeText's YouTube transcript input](https://apify.com/zovo-one/tubetext-youtube-transcript-scraper/input-schema) documents the timestamped-segment format. The segments are evidence for the scan, not a guarantee that any particular video has a complete caption track or that a downstream model found every deadline. The cases above are static examples, not a live run.
