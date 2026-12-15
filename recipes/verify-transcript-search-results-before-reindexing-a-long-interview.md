# Verify transcript search results before reindexing a long interview

An editor can accept keystrokes immediately but still show results for the previous query. Or the results can be correct and click-to-seek can land on the wrong word. Test those three behaviors separately before rebuilding the search index or paying to transcribe again.

1. **Choose known words in the approved version.** Use an authorized interview fixture with the same word spoken by two speakers, a corrected line, and a distinct occurrence in another sequence. Record where each should appear and the cue or word time in the delivery timeline.
2. **Check input and settled results separately.** Type, edit or clear a query while playback is active. See whether typing and playback respond. Then check that settled results correspond to the current query, speaker filter, sequence and transcript revision. A late result for an old query should not replace the current result. For cleared input, check the tool’s intended empty-query behavior rather than treating an old match as current.
3. **Check the click target.** Select a correct result and verify playback at the expected occurrence. If the editor uses source and sequence timecodes, compare against the relevant timeline. A match in the correct row and a jump to the right time are separate checks.
4. **Isolate the fault before rebuilding.** If the result belongs to another query, speaker or revision, correct that handoff first. If a current result points to the wrong time, inspect its timeline mapping. Only a repeatable missing expected match on the verified current transcription is evidence to investigate indexing; it is not evidence the underlying transcript needs to be replaced.

| What happened | Record it as |
| --- | --- |
| Input responds but results are still loading | Input verified; result pending |
| Settled result belongs to an older query or sequence | Stale result |
| Same word matches the wrong speaker after a filter is settled | Wrong filter result |
| Expected word is absent in settled results for the verified revision | Missing expected match |
| Correct row sends playback to another occurrence | Incorrect seek |
| Expected occurrence is selected and verified at the delivery time | Verified for that test case |

**Example:** In a made-up interview, two speakers say “pilot.” Filtering to the second speaker leaves a match at 18:40. If clicking it jumps to the first speaker at 02:10, report a seek mismatch, not slow search or corrupt transcript.

[A1Edit issue #103](https://github.com/panelab/a1edit/issues/103) requests search during long-interview playback, speaker filtering and precise seeking. It is not a measured latency result. The checklist was exercised against 12 synthetic decisions; no interview, live editor or service was tested.
