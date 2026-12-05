# Keep recurring terms consistent when translating subtitles in batches

For a long video, translate from a frozen source caption track. Give every batch the same approved glossary, but keep the original cue IDs and timecodes. A glossary decides how to write certain words; it doesn't decide when a cue appears.

## Worked example (fictional, no translation run)

| Source cue | What to keep or translate | Reason |
| --- | --- | --- |
| 0041 at 04:10, “Proyecto Mercurio” | “Project Mercurio” | This is a named project; use the approved rendering. |
| 0093 at 09:22, “el planeta Mercurio” | “the planet Mercury” | Same spelling in the source, different meaning. A rule for every instance of “Mercurio” would mislabel one of these. |
| 0146 at 13:05, “Proyecto Mercurio” | “Project Mercurio” | Same term as cue 0041, even though it is translated in a later batch. |

Approve the narrow phrase instead of replacing every occurrence of the ambiguous word. Save a glossary version beside the translation, so a retried batch does not silently use different terminology. If a term spans two cues, read adjacent cues together and then check the exported timings.

## Before publishing the translated track

1. Compare the source and target cue IDs and times. Flag missing, empty or duplicate cues for review rather than silently dropping them. If you need to split or merge cues for readability, make that a separate timing pass.
2. Check at least one glossary match, one same-spelling counterexample and a repeated match in a later batch. Matching rules differ by translation service. For instance, [Google Cloud Translation’s glossary documentation](https://docs.cloud.google.com/translate/docs/advanced/glossary) says matching is case-sensitive by default. Review reading speed and line breaks after translation.
3. Keep the original caption file even when the translated track passes. See the [WebVTT format reference](https://www.w3.org/TR/webvtt1/) for how timed cues are represented.

If the video already has an authorized caption track, use that first. For supported published YouTube videos, [TubeText YouTube Transcript & Subtitles API](https://apify.com/tubetext/youtube-transcript-fast) documents timestamped text and optional SRT as source material. The glossary translation and cue review above are downstream steps, not TubeText features. Check [pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing) before a new export.
