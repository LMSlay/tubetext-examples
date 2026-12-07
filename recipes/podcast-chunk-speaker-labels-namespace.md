# Why the same speaker ID changes after splitting a podcast transcript

If each audio window was labelled independently, **the window is part of the speaker ID**. Concatenate the transcript in episode-time order, but do not merge people on the string `SPEAKER_00`. Do not count prefixed IDs as people either.

## Check the join, not just the speaker count

In this fictional two-person interview, two audio windows overlap by 20 seconds. Times below are already converted to episode seconds. The identities in the last column are manually verified in the fictional fixture, not model output.

| Window | Episode seconds | Local label | Reviewed identity |
| --- | --- | --- | --- |
| A | 280–285 | SPEAKER_00 | Host |
| A | 291–295 | SPEAKER_01 | Guest |
| B | 282–285 | SPEAKER_01 | Host |
| B | 291–295 | SPEAKER_00 | Guest |
| B | 310–315 | SPEAKER_02 | Unknown |

A global grouping on the raw label mixes host and guest. Prefixing with the window separates all five local IDs but does not reveal five people. The reviewed mapping gives **two verified identities plus one unresolved local ID**. In this example an overlap reviewed against the original audio links A/00 to B/01 and A/01 to B/00. Never infer that B/02 is a new guest just because its number is new.

1. Retain `window_id`, raw speaker label and both local and episode time. Apply the window offset once.
2. Compare the same clean, non-overlapping-in-speech turns in the shared audio. Leave uncertain links unresolved if you have only text, or both voices talk at once. Audio-based tools can use global clustering rather than equality of local labels; [this open-source pyannote pipeline](https://github.com/pyannote/pyannote-audio/blob/main/src/pyannote/audio/pipelines/speaker_diarization.py) is one documented example.
3. After keeping source provenance and reviewing the overlap, retain one reading copy of duplicate transcript cues. Score missing words separately from speaker mistakes: getting more of the words right does not guarantee that the names are right.

The [TubeText Podcast Transcript input](https://apify.com/tubetext/podcast-transcript/input-schema) documents optional beta `speakerLabels` and additional `speakers` / `speakerText` fields for readable speaker turns. Treat them as estimates, not biometric identities or global IDs across separately processed files. Check [current pricing](https://apify.com/tubetext/podcast-transcript/pricing) before enabling the option.

The table is synthetic and its ID counts were checked offline. No recording was uploaded, and no model or Actor was run.
