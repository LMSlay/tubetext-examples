# Verify complete podcast audio before transcribing

A download button, an audio filename or a successful request does not prove you have the full episode. Check that the downloaded file decodes, contains the intended segments and uses the same timeline you will cite in the transcript.

## Use a small fixture with obvious segment boundaries

Use a recording you own with three short segments, each with a distinct spoken marker. In a synthetic assembly with no gaps or overlaps, a 4-second INTRO, 7-second INTERVIEW and 3-second OUTRO total 14 seconds, and their boundaries are at 0, 4 and 11 seconds. If your real assembly adds gaps, overlap, ads or trims, take the expected timeline from the intended finished episode instead of summing lengths.

| Check | Evidence to collect |
| --- | --- |
| Whole-episode download | An actual new non-empty file was saved, not a disabled button, error response or unchanged previous download. Confirm it opens and seek to the final marker. |
| Actual format | Inspect the container and codec with a media probe. For example, a RIFF/WAVE container with PCM audio is not MP3 just because the filename ends in `.mp3` or the response advertises `audio/mpeg`. A filename change does not transcode a file. |
| Order and completeness | Listen for INTRO, INTERVIEW and OUTRO in order, confirm boundary positions and compare decoded duration against the intended assembly, allowing for documented encoding or container behavior. |
| Transcript handoff | Use the verified final media revision. After transcription, compare one cue near each boundary against that same file. If the intended public episode has a different edit, verify its timeline separately. |

Keep the original source files. Test a deliberately incomplete download and a mislabeled file as negative controls. Do not pay to re-transcribe a file that is still missing part of the episode.

A [public podcast download report](https://github.com/sarvamai/sarvam-ai-cookbook/issues/303) motivates the checks. The issue is closed; use this as a general acceptance checklist, not a report of a current bug. These examples are synthetic and do not verify that app or promise a fix. TubeText Podcast Transcriber supports documented public episode sources; this checklist does not imply support for a particular local upload or mislabeled format.
