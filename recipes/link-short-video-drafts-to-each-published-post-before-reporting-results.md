# Link short-video drafts to each published post before reporting results

An editor can produce five vertical clips from one long recording, but five exported files are not necessarily five public posts. An upload can remain a draft, go private, fail moderation, or produce several posts. A performance report must keep the actual post identities separately from the editor's export IDs.

An [open creator-workflow issue](https://github.com/5hirish/duct/issues/969) asks for short clips from a long cut, framing, captions, scheduling and eventually post performance. This is an implementation request for the author's own editor, not proof of a delivered product or a purchase of a third-party analyzer.

## A separate record for every stage

For an owner-authorized workflow, store the original source revision, approved clip interval, export revision and destination/account in the private production record. Do not automatically carry approval across a changed edit; see the [editor handoff checklist](hand-off-timecoded-clip-candidates-for-editor-review.md).

Then keep the publishing action and actual public object separate. TikTok's December 16, 2026 [Get Post Status description](https://developers.tiktok.com/docs/en/content-posting-api-reference-get-video-status) identifies an upload or posting action with a `publish_id`. Its documented field `publicaly_available_post_id` contains actual public identifiers only when available after moderation. The [post status lifecycle](https://developers.tiktok.com/docs/en/content-posting-api-track-post-status) distinguishes inbox delivery, completion, public availability, and later withdrawal from public availability. An upload can lead to more than one post. The identifiers are therefore not interchangeable.

| Record | Identity to retain | Not yet evidence of |
|---|---|---|
| Candidate | Source revision and approved source interval | Rendered file |
| Export | Exact media revision and destination-specific caption/framing checks | Post or public availability |
| Posting action | Platform, owner/account scope and the action ID | A public post ID |
| Public post | Platform and exact returned post ID; current verified visibility when available | Independent viewers, sales or profit |
| Measurement | Post ID, metric definition, source and measurement window | A causal effect of the edit |

Keep post IDs lossless, for example as strings in a spreadsheet. If one posting action has two reported public IDs, record both and deduplicate repeated reports of the same ID. If the platform has not returned a public ID, leave the result unknown/pending instead of inventing one. A status request itself can succeed even if a posting action failed. Respect the platform's authorization and failure rules; do not re-upload on an ambiguous completion, or retry a blocked access or spam-related failure.

## Fictional reconciliation

These are invented keys, statuses and observations, not real platform responses.

| Export | Posting action | Observation | Public post |
|---|---|---|---|
| cut-A v2 | task-1 | Inbox delivered, not posted | unknown |
| cut-B v1 | task-2 | Completed without a public ID yet | unknown |
| cut-C v3 | task-3 | Two public IDs confirmed | post-X, post-Y |
| cut-C v3 | task-3 | Repeated notification for post-X | same post-X |
| cut-D v1 | task-4 | Failed | none confirmed |
| cut-E v2 | task-5 | Public post later no longer public | post-Z (historical, not currently public) |

Five exported clips, five actions, three distinct historically confirmed public post IDs, two currently public in the fixture. The repeated notification adds zero posts. The pending records do not mean zero views. If post-X and post-Y later show 100 and 80 views over the same comparable window, the sum is 180 view events across the two posts, not 180 different people. Do not combine platform metric definitions or assign both results to the source long video's ID.

For YouTube, a separate video resource also has a unique ID; the [official videos resource](https://developers.google.com/youtube/data/reference/rest/v3/videos) separately exposes processing and visibility/scheduling fields, and the [Analytics data model](https://developers.google.com/youtube/analytics/data_model) describes owner-authorized dimensions and metrics. Keep the actual public release and its measurement window separate from upload processing. Do not infer TikTok status behavior from YouTube or vice versa.

## Where TubeText fits

[TubeText Video Breakdown AI](https://apify.com/tubetext/video-breakdown-ai/output-schema) organizes content structure, opening hooks, pacing and visual breakdowns of supported accessible videos. It can help prepare an editorial review on a reference you have permission to process. Its output is not a rendered 9:16 file, burned captions, scheduled job, posting response, or private per-post analytics. Editing, publication, platform authorization and actual metrics require the creator's own workflow. Check current pricing before running any permitted analysis; base, extra-minute, processing or start charges may apply.

This is a static reconciliation worksheet. No video, account, upload, platform API operation, Actor or measurement run was performed.
