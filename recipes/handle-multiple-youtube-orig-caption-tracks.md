# When several YouTube caption tracks look like the original

A tool may show several candidate tracks with an `-orig` suffix. Do not simply select the first candidate. In a [reported claude-video case](https://github.com/bradautomates/claude-video/issues/247), a tester said automatic selection returned Arabic for an English video while explicit English selection returned the expected text. This is a reported case, not an independently reproduced YouTube or TubeText defect.

[YouTube explains](https://support.google.com/youtube/answer/13338784) that multilingual videos can default to preferred dubbed audio and that automatically generated captions use the original audio language. A caption download's [translation language](https://developers.google.com/youtube/data/reference/rest/v3/captions/download) describes translation of the selected caption, not transcription of the audio currently playing.

## An export acceptance check

Record the video ID, confirmed original audio language, requested language and available track identifiers. If you need a verbatim original-language quote, sample actual original audio against the selected captions. Do not pick a candidate based on a suffix alone. If selection or provenance cannot be confirmed, mark it ambiguous rather than silently presenting translated text as the speaker's words.

| Fictional set of candidates | Export acceptance |
| --- | --- |
| English original confirmed; `ar-orig` selected automatically | Reject as original English; do not count it as a successful original-language export. |
| English original confirmed; `en-orig` selected | Correct language candidate; provenance and alignment still need checking. |
| Two English candidates; neither associated with a verified source track | Ambiguous, even though language matches. |
| Spanish translation requested and labeled as translated from English | May be useful for reading; is not an original-language quote. |

[TubeText's YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast) documents language preferences. Check the actual output before claiming original-track selection. The checklist is illustrative, not a live transcript test, a fix to claude-video, or a promise of audio-track detection.
