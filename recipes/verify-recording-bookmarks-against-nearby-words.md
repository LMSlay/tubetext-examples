# Verify recording bookmarks against nearby words

A bookmark is a moment in the source recording, not just a label for the segment containing it. A summary can describe the correct minute while missing what was said at the bookmark. Keep the original source time and make the precision of any derived evidence explicit.

[WristNote issue #82](https://github.com/canhta/WristNote/issues/82) reports that some flag summaries described the broader segment but not words near the intended bookmark. Those observations are from the reporter's fixtures, not independently reproduced results or a general accuracy claim.

## Start with the source moment

1. Identify the exact recording revision, time origin and original bookmark. If the transcript came from a trimmed clip, verify its offset against the complete recording before matching. Retain both the source timestamp and any derived transcript location.
2. Set a review window suited to the task before inspecting matches. If reliable word-level times are available, select the words inside that window and listen to the approved source. With segment timestamps only, give the segment range and label the evidence coarse unless listening independently establishes the moment.
3. Add a distractor to the test: the same phrase elsewhere in that minute, a nearby speaker change, or an unrelated sentence inside the same long segment. The correct match needs the right words at the right time. A good summary of the surrounding segment isn't an exact match.
4. When speech is unclear or a bookmark falls in silence, keep the original marker and tell the reviewer that the nearby words are uncertain or absent. Don't move it to the nearest convenient quote. Preserve precise timestamps only when supported by the input and review.
5. Verify the final exported reference with the intended media revision. Open it, seek to the marker, and compare the expected phrase where one exists. Keep the observed time range, matching evidence, and uncertainty in separate fields so downstream tools don't turn a rough estimate into an exact citation.

## Synthetic acceptance cases

These fixtures check decisions rather than transcription accuracy. No real audio, application, or external service was used.

| Fixture | Expected decision |
| --- | --- |
| Known words within the preset window, verified against source | Accept the local evidence |
| Same words later in the same large segment | Reject as the bookmark anchor |
| Correct segment but no word times or independent listen check | Label the evidence as a range |
| Timestamped words disagree with actual playback | Hold and check alignment |
| Transcript came from a cut with a verified offset | Map back to the source and retain both times |
| Clip offset cannot be established | Do not publish an exact citation |
| Bookmark is in intentional silence | Keep the timestamp, with no attached quote |
| Nearby talk overlaps and words are unclear | Retain marker and flag uncertainty |
| Different speaker utters same phrase elsewhere | Reject the wrong turn as evidence |
| Summary is useful but describes the full minute | Keep it separate from moment evidence |
| Export opens a different revision of the recording | Hold the citation and verify identity |
| The spoken phrase is confirmed, but evidence doesn't justify milliseconds | Report only supported precision |

Keep the input version, original time, review window, verified phrase/range and export revision. Approval is about what the listener hears at that marker, not whether a segment summary sounds plausible.
