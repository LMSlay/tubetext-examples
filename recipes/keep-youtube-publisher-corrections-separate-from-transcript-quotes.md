# Preserve YouTube publisher corrections alongside transcript quotes

An accurate transcript tells you what was spoken. It does not necessarily tell you whether the publisher still stands by the claim. This matters when a research assistant turns old tutorials, lectures or product demos into searchable notes.

[YouTube Studio's video-settings help](https://support.google.com/youtube/answer/57404?hl=en-CC) and [YouTube's correction guide](https://blog.youtube/news-and-events/how-to-add-corrections-to-youtube-videos/) describe timestamped corrections added to a video's description after publication. These notices can appear in the playback interface even though the original spoken audio has not been replaced. Availability varies; lack of a correction card does not establish accuracy.

## Keep three separate records

1. **Speech evidence**: video ID, source URL, language, caption/AI source, original words, and start/end time if available.
2. **Publisher notice**: same video ID, timestamp and text of the notice, description version or observation time. Keep this outside the transcript so that it is not represented as something spoken in the video.
3. **Research conclusion**: whether the notice addresses the quoted claim and what further verification is needed. A correction is the publisher's statement, not independent confirmation of its new claim.

The [TubeText YouTube Transcript output schema](https://apify.com/tubetext/youtube-transcript-fast/output-schema) documents video ID, URL, transcript, caption/AI source and timed output options. It does not promise a parsed or independently verified corrections list. Obtain description metadata separately through your permitted source; for example, [YouTube's video resource](https://developers.google.com/youtube/data/reference/rest/v3/videos) documents `snippet.description`. No new API integration is assumed here.

## Illustrative research export

The six examples are fictional, not quotes from real creators. Imagine a search for the current firmware version mentioned in a tutorial.

| Video | Speech at time | Description observation | Report state |
| --- | --- | --- | --- |
| A | 01:10: “Version 3 is required.” | Verified same video; correction at 01:10 says version 4 | Show speech and correction separately; do not recommend version 3 |
| B | 02:00: “Version 3 is required.” | Verified same video; note at 04:20 concerns a different accessory | No matching notice; do not attach unrelated correction |
| C | 00:40: “Version 3 is required.” | Description could not be retrieved | Notice coverage unknown |
| D | 01:10: “Version 3 is required.” | Description of a reupload with a different video ID says version 4 | Wrong identity; do not join |
| E | 03:15: “Version 4 is required.” | Same video description checked; no notice found | Speech assertion only, still not independent verification |
| F | No usable transcript delivered | Same video has a timestamped correction saying version 4 | Publisher notice only; no reconstructed quotation |

There are five speech records, one directly matched correction, one unrelated notice, one unknown description, one identity mismatch, and one checked description without a notice. The sixth row has a notice but no usable speech record. None proves that a particular firmware version is in fact required today.

## Acceptance checks

- Match exact video IDs before timestamps. A similar title or reupload is not enough.
- Keep the original speech text untouched even when the publisher disputes it.
- Keep the notice in a different field, and match its subject as well as its time.
- Distinguish a checked description with no notice from an incomplete, unavailable or not-yet-checked description.
- Treat a notice without speech as a metadata statement, not as an audio transcript.
- Recheck current authorized description metadata before relying on a historical transcript for time-sensitive claims.

For an already-captioned video you are allowed to process, use the [Actor's input settings](https://apify.com/tubetext/youtube-transcript-fast/input-schema) and explicitly choose whether AI fallback is appropriate. If you only need existing captions, do not enable optional transcription. Review status before importing a row. A research report can link back to the source and the publisher's note without altering the caption file or presenting the note as spoken text.

This is a static teaching example. No live Actor/API calls, video changes, independent fact verification or delivery guarantees are implied.
