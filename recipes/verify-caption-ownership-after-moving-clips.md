# Verify which clip a caption belongs to after moving a cut

A caption can overlap a clip without belonging to it. A visual cut to B-roll can leave the interview audio playing, so its caption should remain. Conversely, moving the speaking clip can leave an old cue visible at the former position.

## Check audio and cue ownership separately

1. **Identify the edited revision and active audio.** Record which source and audio track are playing through the affected window, along with the intended caption language and role. The selected picture clip is not necessarily the speech source.
2. **Inspect all intersecting cues.** A cue that starts before the window can still be visible throughout it. Use overlap to find what to inspect, not as permission to remove it. Matching text also doesn't establish that two cues came from the same utterance.
3. **Verify the old and new positions.** Compare the approved original cue, the current clip and the audible words at both locations. Replace or trim a stale cue only once you know which cue it is and that it no longer belongs. Keep intentional overlaps, real repetitions and approved cues around the edit.
4. **Open the exact export.** Check both boundaries and any concurrent tracks in the delivery player. Keep the known-good source and a reviewed copy. An operation that returns successfully may still leave the stale caption visible or write no new caption.

For example, an interview cue runs from 12.8 to 15.5 seconds; B-roll covers 13–15 seconds. If the interview audio continues, keep the cue. In a separate edit that moves the speaking clip, compare the original and new positions before removing an old duplicate. If the caption's source cannot be established, leave it unresolved instead of deleting by timestamp or paying for another transcription.

[TandemCut issue #88](https://github.com/OnurrUgur/tandemcut/issues/88) reports two related boundary cases. This is a fictional editorial checklist, not a live test or a claim about all intersections. For supported and authorized YouTube video, [TubeText YouTube Fast](https://apify.com/tubetext/youtube-transcript-fast/output-schema) can supply draft text and optional SRT. It does not determine ownership of timeline clips or repair another editor's captions.
