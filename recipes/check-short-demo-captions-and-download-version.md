# Check that a short demo and its downloadable MP4 tell the same story

The demo on your product page can be current while the download link still gives people an older edit. Verify the two delivered copies, not just the upload preview.

[Jarvis #584](https://github.com/jarvis-la-suite/jarvis/issues/584) asks for a captioned 30–45 second walkthrough, a downloadable MP4 and an honest editing note, linked from the site and README. This synthetic acceptance example is not a demo of Jarvis or a live delivery test.

## A 36-second handoff example

| Time in approved revision R2 | Visible milestone | What to verify |
| --- | --- | --- |
| 00:04 | Start a note | The start instruction arrives at the matching screen. |
| 00:12 | Sample speech | The caption matches what is heard, not the original script. |
| 00:23 | Open the generated summary | The caption does not start in the preceding shot after the trim. |
| 00:31 | Show the sharing control | The button and the cue are not obscuring each other. |

Write down the final duration, language, revision label and two distinctive checkpoints from the approved edit. Export captions against that final cut; don't reuse the cue file from an earlier trim without checking it.

1. **Hosted copy:** Open the published page the way a reader would, turn captions on, and play or seek to the checkpoints. Test the video from the README path too. Compare visible action, captions and the editing disclosure. For example, if pauses were removed, say so rather than implying uninterrupted real-time speed.
2. **Downloaded copy:** Follow the live download link and open that specific MP4 outside the hosted player. Recheck the same revision and cue checkpoints. A separate WebVTT file loaded on the web page does not follow a standalone MP4. If the MP4 is supposed to have captions, confirm they are either selectable in that file's intended player or burned into the image, whichever you promised. If you provide a separate caption download, label it as separate and verify its match with the MP4.
3. **Compare, then ship:** Hosted transcodes need not be byte-identical to the downloadable MP4; compare the edit and caption behavior you promised. For a fixed downloadable master, a matching checksum can additionally prove which exact file was served. If the download still shows revision R1, correct that link or artifact before announcing the demo; re-transcribing R2 does not fix an old download.

This checklist uses synthetic timing. TubeText can supply text and timing for review; caption generation does not prove the final media was edited, published, or playable with captions.
