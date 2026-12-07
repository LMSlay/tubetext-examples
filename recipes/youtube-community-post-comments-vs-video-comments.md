# Keep YouTube Community post comments separate from video comments

A YouTube post can include a video and have its own discussion. Sending the linked video's ID to the comments endpoint answers a different question: it retrieves comments on the video, not the people responding to the post.

The [YouTube Data API reference](https://developers.google.com/youtube/data/reference/rest/v3/commentThreads/list) documents `videoId` and `postId` as different filters. As of December 2026, comment threads for posts are in a pilot restricted to approved Google Cloud projects. The docs describe broader access as planned for 2027, not current access. Don't interpret a post retrieval failure as zero comments or assume signing in enables the pilot.

## Fictional source check

| Evidence or input | Record |
| --- | --- |
| A public Community post embeds Video A | Record the post and video separately; the post's discussion belongs to the post |
| `videoId=A` returns 18 rows in an authorized video sample | 18 sampled video threads; post reply count remains unknown |
| A post lookup fails for a project without pilot access | Post thread coverage unavailable; don't fill the count with 0 or retry under the video's ID |

Save source type and ID alongside each result. If you have permission to use a public discussion, check the target directly and label manually assessed notes as a separate sample. Do not merge comment totals, themes or sentiment across the two only because they link to the same video.

The [TubeText YouTube & TikTok Comments input](https://apify.com/tubetext/youtube-tiktok-comments-api/input-schema) documents supported **video links**. It doesn't document Community post ingestion or access to the YouTube pilot. This is a synthetic source audit; no live comments were read and no Actor ran.
