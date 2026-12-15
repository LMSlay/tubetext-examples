# Keep karaoke highlights inside approved subtitle cues

A word list can match a reviewed subtitle line exactly and still have the wrong timestamps. If a caption approved for 0–1 s appears at 3 s after karaoke is enabled, don't move the approved caption to follow the word timings. Turn off word highlighting for that cue and keep the sentence visible at its approved time.

## Check before rendering

1. Put the approved cues and word timings on the same exported timeline and in the same units. Apply any trim offset once, then verify against the actual exported cut.
2. Associate words with their own cue in order. Check text and word coverage separately from timing; matching the joined text across the whole file doesn't establish which cue owns a word.
3. For each word, check that `cueStart <= wordStart < wordEnd <= cueEnd`. A word may end exactly at the cue boundary. It must not extend into the next caption, even if both cues contain the same word. For one-at-a-time highlighting, also reject ambiguous overlapping word spans.
4. If metadata is missing, incomplete, or invalid, preserve the reviewed cue text and interval and render it without active-word highlighting. If an importer rejects the input, fix the supplied timing or remove the optional word layer before retrying; don't stretch sentence cues.
5. Watch the export at the start and end of each affected cue and at the next cue's first word. If your editor supports both legacy and manifest render paths, repeat the same check on both. Inspect the rendered clip, not just the time values: rounding at output frame or subtitle-event boundaries can still change what appears.

| Reviewed cue | Word metadata | Expected for this check |
| --- | --- | --- |
| 0–1 s | Exact text, word spans 3–3.9 s | Sentence at 0–1 s, no karaoke |
| 0–1 s | One word spans 0.6–1.4 s | Sentence at 0–1 s, no karaoke |
| 0–1 s, then 1–2 s | First cue's last word ends at 1 s; next cue's first word starts at 1 s | Each word may highlight in its own cue |

[Spawn clipper issue #4530](https://github.com/Spawn-Backrooms/spawn/issues/4530) describes the displaced and crossing spans on a legacy path and contrasting manifest validation. This is a static QA recipe, not a claim that the application or a hosted Actor has been run or fixed.

*TubeText*
