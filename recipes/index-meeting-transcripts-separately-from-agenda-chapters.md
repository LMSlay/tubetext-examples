# Index meeting transcripts separately from agenda chapters

A WebVTT file can contain the words spoken in a recording or just chapter titles. Keep those in separate search fields. A hit for “Budget hearing” might point to the agenda heading, not to a person saying those words. The [HTML track specification](https://html.spec.whatwg.org/multipage/media.html#the-track-element) distinguishes chapters from captions and subtitles even when they use the same file format.

## What to store

| Record | Minimum fields | What it can support |
| --- | --- | --- |
| Chapter | Recording ID, revision, title, start/end, chapter source | Navigation |
| Spoken cue | Recording ID, revision, locale, track role, source, start/end, text, review status | A search result with playback at the cue |
| Named quotation | Spoken cue plus confirmation against the audio and verified speaker identity | Attribution to a named person |

Use the provider's track role or a reviewed source mapping. Do not guess the role from a `.vtt` suffix or a filename containing “transcript.” If the role is unknown, hold the file for review. Keep translations separate from the original speech and label their locale. A guess from an agenda, automated speaker label, or list of attendees is not a verified identity.

## A small workflow

1. Select an authorized recording and its exact cut. Save the recording and track versions together. When the recording changes under the same URL, mark the old cue times stale until reviewed against the new cut.
2. Validate spoken cues before indexing: nonempty text, expected locale, finite timestamps, start at or above zero, end after start, and end no later than the recording duration. Missing cues stay missing. Don't generate matching text from the chapter titles.
3. Add a chapter label to a cue only if one reviewed chapter fully contains it. For overlaps, boundary-crossing cues, or unreviewed chapter mappings, return the cue without a chapter label. Chapter matches can still appear as a separate “Agenda” result.
4. Link each spoken result to the matching recording and cue start. Use the host's supported time-link format, or provide the timestamp separately if deep links aren't supported. Test a hit against the exact recording. Label machine text as unreviewed; check the audio and speaker separately before quoting by name.

**Fictional check:** The agenda chapter “Budget hearing” runs from 05:00 to 12:00; the reviewed caption at 06:43 says “the vote moved to Thursday.” A query for “Budget hearing” should find the agenda heading. A query for “moved to Thursday” should open the exact recording at 06:43. Until someone verifies who spoke, leave the name blank. Neither result replaces official minutes.

This distinction matters outside the example: in its [sample of Dutch local meetings](https://github.com/ontola/openbesluitvorming/blob/main/API.md#use-case-spoken-word), OpenBesluitvorming checked 400 meetings and found chapters and speech tracks had different coverage, with no speaker IDs in the sample. Don't assume that a meeting with chapters has searchable speech or that transcript search provides names.

For authorized YouTube recordings, [TubeText YouTube Transcript](https://apify.com/tubetext/youtube-transcript-fast/input-schema) can supply the transcript input. Request `includeSegments` if you need timing, or `includeSrt` if your importer expects SRT. Check the returned coverage and language. The AI fallback has a duration limit (15 minutes by default, configurable up to 180); don't assume it covers an entire long recording without captions. This is a static workflow example, not a live import, an official record, or accessibility certification.
