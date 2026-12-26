# Verify subtitle alignment after a long lead-in or omitted speech

A subtitle can have valid SRT syntax and still point at the wrong spoken phrase. In particular, a repeated phrase before the intended passage, a quiet lead-in, and additional speech after the transcript ends can make the first or last cue misleading.

## Make an anchor sheet before retiming

Use an authorized copy of the exact audio or video, and retain the original transcript. Record the media version, channel or language, chunk offset in the full recording, and the measured start and end of each reference phrase. Listen to the beginning and end separately; also check an interior phrase and any untranscribed speech.

Example: invented 30-second chunk beginning at full-media time 120 seconds. The phrase chosen for a cue begins at local 19.4 seconds and ends at 21.1 seconds. A separate untranscribed phrase occurs at local 26.0–28.0 seconds.

| Case | Local cue (s) | Expected local phrase span (s) | Result with 0.25 s example tolerance |
| --- | --- | --- | --- |
| Correct | 19.4–21.1 | 19.4–21.1 | Both boundaries match |
| Early occurrence | 0.8–2.5 | 19.4–21.1 | Both boundaries wrong |
| Trailing speech absorbed | 19.4–27.5 | 19.4–21.1 | End wrong |
| Only last boundary matches | 16.1–21.1 | 19.4–21.1 | Start wrong |
| Missing reference | 19.4–21.1 | Unknown | Not verified |

Correct full-media boundaries are 139.4–141.1 seconds. Convert only once: if the cue is already on the full-media clock, do not add 120 seconds again. The tolerance is illustrative and should be chosen for the intended output. The early case does not justify shifting every cue, especially if the other cases have different error directions.

## What to examine

1. Check that the same phrases occur in the actual waveform, at the intended occurrence and language.
2. Separate missing words from incorrect time boundaries. A later spoken sentence outside the transcript is a coverage issue, not automatically part of the last cue.
3. Compare both edges and interior anchors against the original media. Correct one cue or a verified span rather than stretching all subtitles based on a single error.
4. If using a separate alignment tool, preserve the original version and check the new output on repeated phrases, long gaps and noise. Prefer evidence from the source recording over a successful synthetic test.

[WhisperX issue #1451](https://github.com/m-bain/whisperX/issues/1451) reports an unexpectedly early timestamp for an audio chunk. [PR #1552](https://github.com/m-bain/whisperX/pull/1552) describes controlled tests and a proposed revision, with tradeoffs for trailing speech and noise. It is not a verified fix of that original recording. The [TorchAudio alignment tutorial](https://docs.pytorch.org/audio/main/tutorials/forced_alignment_for_multilingual_data_tutorial.html) explains how waveform and normalized transcript are inputs to a separate alignment procedure; its older APIs are deprecated.

## Where TubeText fits

[TubeText YouTube Transcript and Subtitles](https://apify.com/tubetext/youtube-transcript-fast/output-schema) documents plain text, timestamps and SRT for supported video inputs. These artifacts provide a starting point for checking against authorized media. They do not demonstrate measured word-level accuracy, forced alignment, or repair of the timing issues described above.

All examples are synthetic time coordinates, not a model benchmark, an actual video, live API output, or a claim of corrected subtitles.
