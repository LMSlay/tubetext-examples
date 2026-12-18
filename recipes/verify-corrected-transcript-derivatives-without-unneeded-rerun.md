# Check where a transcript correction actually took effect

An approved correction can appear in the editor while the downloaded subtitles, searchable snippet or notes still show the old words. Check what downstream readers receive before re-running transcription or a paid summary.

[corpuslm #150](https://github.com/nagarkar/corpuslm/issues/150) describes a workflow where review answers don't immediately reach derived artifacts and some corrections can trigger a new model digest. This is a synthetic delivery checklist, not a change to corpuslm.

| Approved edit at 00:14 | Which output needs attention | What not to assume |
| --- | --- | --- |
| Correct product spelling from “North Star Pro” to “Northstar Pro”; recorded meaning and timing unchanged | Regenerate text and subtitle exports from the approved segments if supported. Query the affected revision in the search index. | A saved edit does not show that an index or download is current. |
| Fix the speaker label from Pat to Sam with no change to the spoken words | Refresh the speaker map and attributed copies; review any note saying who took the action. | An unchanged sentence can still change ownership. |
| Change “we shipped” to “we haven't shipped” after listening | Correct the approved segment and flag summaries, notes and decisions for semantic review. | A string replacement in a digest isn't proof it's still faithful. |

1. Keep the original recording/transcript and the approved corrected version distinguishable. Record source ID, revised segment ID, timing, and approved text or speaker. Preserve cue timings unless the review explicitly changes them.
2. Open the new SRT and read the same segment, then query the receiving search index and open its actual hit. Search can normalize terms, so verify text and revision rather than requiring an old query to return zero results. Check the served notes or summary version separately; an old downloaded copy will not update on its own.
3. Use deterministic export or index rebuild where the tools support it. Flag a summary whose meaning or attribution might change. If fresh model work is necessary, decide whether to re-review it manually or authorize that separate job; don't silently start it.
4. Record an observed state for each artifact: current, stale, or not verified. Do not treat a reviewed transcript as proof every reader has received the correction.

TubeText can provide the source transcript and cue times for this handoff. This example does not claim that a particular application supports cache-only rebuilding or that any run or charge occurred.
