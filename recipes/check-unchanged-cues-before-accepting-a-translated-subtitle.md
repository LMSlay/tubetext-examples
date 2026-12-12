# Check untranslated cues before accepting a translated subtitle file

A translated SRT can contain all the cue numbers and still leave dialogue in the source language. [A Subtitle Edit user reported](https://github.com/SubtitleEdit/subtitleedit/issues/17639) receiving the original line when translation failed, with no easy way to locate those lines afterward. An unchanged cue is a review signal, not proof that it failed.

## Match the source and the delivered file

1. Keep the approved source subtitle unchanged. Record the exact video edit, source revision and requested target locale. Review the actual exported file, not only the translation job's status.
2. Reconcile the cues. Match cue IDs and time ranges where they're stable; if translation intentionally splits or merges lines, record those mappings rather than matching by row number. Keep any timing changes separate from translation fixes.
3. Look for missing responses, empty text, returned source dialogue and omitted cues. If you receive per-item statuses, keep them alongside the corresponding source span. A top-level success or equal-sized batch does not prove every cue has translated content; check the [response fields](https://docs.cloud.google.com/translate/docs/reference/rest/v3/TranslateTextResponse) rather than using only a generic success indicator.
4. Have a reviewer who understands the target locale inspect flagged lines in context. Once repaired, reopen the export with the delivery edit and confirm the replacement is on the right cue.

| Fictional source and result | What to do |
| --- | --- |
| “The building closes at six.” appears unchanged in a Spanish export | Flag as probable untranslated dialogue; verify before delivery. |
| “Studio 8” or a URL is correctly kept in both locales | Keep it; don't retry just because the string matched. |
| A changed line lost the word “not” | Correct it after review. Different text is not proof of a good translation. |
| Two source lines became one target cue intentionally | Verify coverage and reading time against the recorded mapping. Do not infer a missing line from numbering alone. |
| The tool returns an error or blank for a required cue | Keep the approved source; repair only the target cue or explicitly mark it unresolved. |

If approved source captions already exist, you do not need new speech recognition to fix a translation. Only if authorized source audio truly lacks usable text, [TubeText's audio and video transcript Actor schema](https://apify.com/tubetext/any-video-podcast-transcript/output-schema) lists transcript and subtitle fields you can use for a draft. It does not verify another tool's translation. This checklist uses fictional examples and does not claim a live result.
