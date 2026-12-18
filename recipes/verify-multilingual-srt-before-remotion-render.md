# Verify multilingual SRT before a Remotion render

If imported captions fail on Chinese punctuation or a French apostrophe, inspect the export and import separately before paying to transcribe the media again. The file may already have the correct words and timing.

## Compare the exact text at three points

1. Read the original SRT as UTF-8. Pick cues with distinctive characters such as `你好，世界！`, `¿Listo?`, `L’été` and `سلام، دنیا`. Save the original cue text, cue boundaries, and line breaks. Don't strip non-ASCII text as a fallback.
2. Inspect the caption objects that the editing pipeline hands to the renderer. Confirm the same text and start/end times. If the pipeline converts word-level Whisper JSON, compare that path separately from direct SRT import. A failure in the word-level converter doesn't establish that SRT is invalid.
3. Render only the short comparison interval in the actual composition before accepting the full job. Look for missing glyphs, incorrect right-to-left layout, broken wraps, or text hidden beneath other layers. Correct text in a caption object isn't proof the font and renderer display it correctly.

## Small acceptance fixture

| Condition | Expected result |
| --- | --- |
| Chinese line with full-width punctuation | Both punctuation marks survive import and render. |
| Spanish question and French curly apostrophe | The opening question mark, accents and curly apostrophe survive. |
| Persian line | Text and punctuation survive; visually check right-to-left ordering. |
| Two lines in one cue | Both lines are accounted for, with the expected start/end time. |

[Remotion's SRT parser documentation](https://www.remotion.dev/docs/captions/parse-srt) describes strict parsing for supported versions. A strict parse checks structure, not typography. Its [word-level conversion issue](https://github.com/remotion-dev/remotion/issues/14253) describes a different import path; this checklist isn't a patch for it. If you already have an SRT from a [TubeText Reels export](https://apify.com/tubetext/instagram-reels-transcript/input-schema), you can use that existing file as the input comparison without assuming compatibility.

The spelling, punctuation and line-break examples are synthetic. No Remotion composition or transcription service was run for this guide.
