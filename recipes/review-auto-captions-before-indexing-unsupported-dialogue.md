# Review automatic YouTube captions before indexing them as spoken quotes

A video can have an automatic caption track even when parts of that track do not match its audio. A caption export is evidence of what the track contains, not independent proof of what the speaker said. This matters when building searchable transcripts, quote databases or answers with time references.

[YouTube's automatic caption guidance](https://support.google.com/youtube/answer/6373554) warns that recognition can misrepresent speech and recommends creator review. It also describes expressive English captions that can include sounds rather than words. A bracketed sound cue is not inherently an error.

## 1. Retain the original track and identify its source

The [TubeText YouTube Transcript API](https://apify.com/tubetext/youtube-transcript-fast) can return caption text, time references and SRT when requested. Save the original data and distinguish `source: captions` from `source: ai` where the field is available; a successful extraction is not a quality verdict. Record video identifier, language, capture date, and track/version information when independently available. Do not assume `source: captions` distinguishes manual and automatic tracks. See the [output schema](https://apify.com/tubetext/youtube-transcript-fast/output-schema).

The documented automatic AI fallback is for missing captions. An existing but erroneous native track is not a missing track. Rerunning is neither a guaranteed correction nor necessarily free; see [current pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing), which separates transcript, AI-minute and Actor Start events.

## 2. Review each disputed cue against an authorized audio source

For the same video/audio version, review the cue's time range with sufficient neighboring context. Use these hand-reviewed categories or retain UNKNOWN when evidence is unavailable:

| Review label | Evidence | Spoken quotation eligibility |
| --- | --- | --- |
| CONFIRMED_SPEECH | Words verified against the matching authorized recording | Eligible, with time reference |
| NON_SPEECH | Sound cue verified against the recording | Not spoken dialogue; preserve for accessibility |
| UNSUPPORTED_DIALOGUE | Words in the track but reviewer verifies they were not spoken in that matching interval | Exclude from the spoken-quote index; retain raw caption |
| UNKNOWN | No authorized audio, wrong version, ambiguous sound or incomplete context | Hold for review, do not assert it is false or a verified quote |

Do not use punctuation, brackets, repeated phrases, caption length or genre as conclusive evidence. A quiet interval can still contain speech. Keep non-speech descriptions in the accessibility deliverable rather than stripping all bracketed text. Do not infer lyrics, reconstruct any music or download media from a source you cannot use.

## 3. Example: preserve four cues, index one reviewed quote

Fictional text and timestamps only; this is not a real media transcription, and no caption service or audio model was run. Assume the reviewer has already made the indicated observations for the first three ranges, not the fourth.

| Cue | Start–end (s) | Original text | Review | Spoken-quote index |
| --- | --- | --- | --- | --- |
| A | 0.0–2.0 | The sample is ready. | CONFIRMED_SPEECH | yes |
| B | 2.0–5.0 | [door closes] | NON_SPEECH | no |
| C | 5.0–9.0 | The test finished yesterday. | UNSUPPORTED_DIALOGUE | no |
| D | 9.0–12.0 | The blue indicator is blinking. | UNKNOWN | no, pending |

Result: four original cues remain unchanged; one verified quote is eligible; one sound cue is retained; one contradicted cue and one unresolved cue cannot be cited as verified speech. This classification belongs in a separate review manifest, not in invented Actor output fields. Preserve the original timestamps even when a cue is excluded from the index.

For retrieval-augmented generation, build or rebuild the verified-spoken subset from the manifest, rather than simply flagging a bad cue in a search index that still retrieves it as speech. A separate accessibility or raw-track view may include the other cues with their review status. Track the version of each derived index; when reviews are superseded, invalidate outdated entries only in the corresponding derived view.

## 4. Captions corrections are a separate decision

A channel owner can use [YouTube Studio's caption revision tools](https://support.google.com/youtube/answer/2734705?hl=en) to create an edited track. Retain both raw and revised copies where authorized. Verify text and timing before publishing and never replace an accessibility track solely because a search index excludes its sound descriptions.

For authorized audio from other supported sources, [TubeText Podcast & Video Transcript](https://apify.com/tubetext/any-video-podcast-transcript) documents audio-to-text and timestamp outputs. It is not a guaranteed detector of unsupported native YouTube dialogue; this workflow has not tested model accuracy or invoked either product. Asset permission, correct audio identity, review and publication remain separate from extraction.

## Acceptance checklist

- Original source, version and capture identity preserved.
- All original cue IDs and time ranges unchanged.
- Confirmed spoken quotes only in the verified-spoken index.
- Verified sound cues preserved for accessibility.
- Contradicted and unresolved dialogue explicitly distinguished.
- No claims about speech where audio is absent, unclear or mismatched.
- Export/version and review evidence can be traced independently.
- Any eventual corrected track is authorized and checked against the same recording.

Sources and current product capabilities checked December 26, 2026. Static example only; not an accuracy benchmark or a claim of live processing.
