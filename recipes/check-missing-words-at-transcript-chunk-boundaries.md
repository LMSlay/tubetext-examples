# Check for missing words at transcript chunk boundaries

A subtitle file can open normally, have increasing timestamps, and still skip a phrase where audio was split. For a long recording, spot-check around the actual chunk boundaries before handing over timed captions or indexing the transcript.

## Compare three things at the same cut

1. Save the split times in the original recording's clock. If processing chose its own cut points, do not assume they are all round multiples of 30 seconds.
2. Listen to a few seconds on both sides of each selected cut. Write down a short phrase that crosses it. Include one cut in silence as a control.
3. Compare the phrase in the timed JSON and final SRT. If an independent plain-text export exists, use it as a second check, not as ground truth. Mark quiet gaps as expected; mark missing audible speech or a phrase repeated across overlapping chunks for review.

| Synthetic evidence around a cut | What the check should flag |
| --- | --- |
| Audio: “we ship on Thursday”; timed export: “we ship …”; plain text: complete phrase | Review timed export for dropped speech |
| Audio: a pause between “first” and “second”; both exports contain both words | Expected gap; leave the timestamps alone |
| Audio: “we ship” once; overlapping cues read “we ship we ship” | Review overlap and remove only the duplicate |
| Audio: “ship Thursday”; neither export contains “Thursday” | Review the source audio and both outputs |

An open [vLLM Whisper issue](https://github.com/vllm-project/vllm/issues/58029) documents a case where one timestamped response lost audible words at a split that its plain response preserved. The ensuing comparison also found that plain output could miss words, so agreement or a larger word count does not prove completeness.

When you find a real gap, preserve the original export. Review an overlapping excerpt from the source, restore only speech you can match, and map the corrected cue back to the original clock. Reopen the final SRT and replay that spot. Do not fabricate cues from a plain transcript if you cannot locate them in the recording.

This is a static handoff checklist, not a claim that a particular engine drops words or that TubeText repairs chunk boundaries automatically. If you are evaluating a TubeText export, run this check against the timestamped result you actually plan to use. See also [how to verify timestamp fields in the final export](verify-requested-transcript-timestamps-in-export.md).
