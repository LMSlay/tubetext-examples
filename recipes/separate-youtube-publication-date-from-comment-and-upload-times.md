# Separate a YouTube video's publication date from upload and comment times

When the watch page does not show a date, a comments section is a poor substitute for video metadata. A video may have been uploaded privately, released later, and commented on much later still. What a viewer sees on an individual device is not necessarily a platform-wide change.

## Determine which date you actually need

| Date | What it means | Preferred evidence |
| --- | --- | --- |
| Upload or creation | When the video was initially added | Owner-authorized records, when available |
| Publication | When the video was published | Official video metadata for the exact video ID |
| Comment publication | When a particular comment was posted | That comment's own published timestamp |
| Comment update | When that comment was edited | That comment's own updated timestamp |
| Capture time | When your system observed a result | Your own timestamp, recorded in UTC |
| Transcript position | Elapsed time into the media | Timestamped captions or transcript |

The [YouTube video resource documentation](https://developers.google.com/youtube/data/reference/rest/v3/videos) defines `snippet.publishedAt` as the publication time, with an important exception: for a video that has never been published, such as a nonpublic upload, it reflects creation/upload time. Access to nonpublic content requires applicable authorization. Do not treat this field as an unconditional original-upload timestamp or complete visibility history.

The [comments resource](https://developers.google.com/youtube/data/reference/rest/v3/comments) distinguishes the original comment timestamp from the last update timestamp. The [commentThreads.list documentation](https://developers.google.com/youtube/data/reference/rest/v3/commentThreads/list) supports time or relevance ordering and pagination; returned threads and visible replies are only the observed set. An earliest *visible* comment is not proof of the first comment ever posted. A comment on an accessible unlisted video could predate a later public release.

## Worked example (fictional UTC times)

| Event | Observed or owner-supplied date |
| --- | --- |
| Private creation/upload | 2026-12-01 12:00 |
| Public release | 2026-12-10 15:00 |
| Oldest comment in the visible sample | 2026-12-12 09:00 |
| That comment edited | 2026-12-24 20:00 |
| Metadata captured | 2026-12-25 16:00 |
| Transcript excerpt | 00:02:10 elapsed |

The upload and public release differ by 9 days and 3 hours. The oldest sampled comment is more than a day after publication, and its edit date is later again. None of these are interchangeable. If we have only the comment and transcript and no reliable video date, the publication and upload times are unknown. Do not calculate an apparent upload date using the oldest comment or a transcript's elapsed timestamp.

## Implement a defensible evidence record

1. Match the exact `videoId`, not just title or channel. Try the native description or authorized official metadata first; do not run a transcription service only to recover a date.
2. Preserve the raw date, semantic type, timezone or date-only precision, source and capture time. Never invent a midnight UTC timestamp from a date-only value.
3. For a private/unlisted/members-only video only use records you are allowed to access, and label the known visibility context; do not assume an owner has a complete publication history.
4. If metadata is absent or fails, mark unknown/error separately from any valid date. If the interface appears inconsistent, use the official support route with reproducible details. A different video, oldest comment or local-clock estimate is not a fix.

The [TubeText YouTube Transcript schema](https://apify.com/tubetext/youtube-transcript-fast/output-schema) exposes optional `videoId`, `publishDate`, `durationSeconds`, `timestampedText`, and other fields including source and status. Its `publishDate` is not a documented guarantee of original upload history, visibility transitions, exact timezone precision, or the official API field's semantics; verify it against the intended source when the distinction matters. Transcript positions are within the video rather than calendar events. This is a static example, not a live API or player test. For real transcript work consult [current pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing); Actor Start and transcript fees can apply, and optional AI processing has its own pricing. No Actor was run.
