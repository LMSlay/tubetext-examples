# YouTube comments disabled is not the same as zero public comments

**Keep “no rows returned” separate from “comments unavailable.”** If an API request failed, a blank export cannot tell you whether anyone commented. Even a successful empty response only describes the requested public sample.

[YouTube's comment settings](https://support.google.com/youtube/answer/9483359) distinguish comments that are on, paused, or off. Pausing blocks new comments but keeps existing comments visible. Comments held for moderation aren't public unless approved. Don't infer the owner's setting from an empty public export.

## What to store instead of a single zero

These are synthetic cases to test an import. They are not results from live videos.

| Observed result | Mark it as | Public rows |
| --- | --- | ---: |
| Valid request succeeds; no rows and no next page | Empty for this request | 0 |
| Direct YouTube Data API request returns 403 `commentsDisabled` | Check request parameters; if valid, record comments disabled | Unknown |
| A valid page returns eight public threads and a next-page token | Partial sample | 8 so far |
| Third-party export is blank with no usable status | Unknown | Unknown |

There's a subtle API case: [Google's error reference](https://developers.google.com/youtube/data/reference/rest/v3/errors) also lists `commentsDisabled` for a `commentThreads.list` request that combines `id` and `searchTerms`. Keep the exact reason and request mode. Fix an invalid combination before labeling the video. A generic 403 isn't enough to identify that cause.

For an engagement report, count confirmed empty requests in a separate bucket from unobserved videos. Preserve the video ID, request scope, fetch time and status. Don't interpret a missing public comment as evidence of a hidden, deleted or moderated comment.

[TubeText YouTube and TikTok Comments API](https://apify.com/tubetext/youtube-tiktok-comments-api/input-schema) documents optional raw comment rows via `includeComments`. Check that option before treating missing raw rows in an analysis export as a source failure. The table does not claim that the Actor exposes Google's native error code or moderation data. No Actor was run.
