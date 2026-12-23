# Keep comment preview notes separate from verified comment links

A comment that appears under a video may disappear from the preview as playback continues. The preview's position, a time mentioned in the comment, and the comment's own link are different things. If a viewer wants to return to one specific comment, a text match is only a lead.

## Three useful fields

- **Video and moment:** the video URL plus the playback position when the preview was seen. If the comment mentions a time such as 03:12, record that separately; it might refer to another moment.
- **Comment reference:** the visible comment's own shareable link, when the viewer has actually found it. [YouTube Help](https://support.google.com/youtube/answer/6000976?hl=en) explains how selecting a comment's posting timestamp can generate a highlighted-comment link in the browser. This is not the playback timestamp or evidence that the creator pinned it.
- **Observation and access state:** when the note was made, whether the exact source was verified, and whether it is still available. If only a fragment was seen, keep it distinct from a verified quote.

The [TubeText comments documentation](https://apify.com/tubetext/youtube-tiktok-comments-api) describes retained comment text, dates, reaction counts and mentioned video times. Its public description does not establish a direct link for every comment, complete reply coverage or retrieval of the same preview shown to a viewer. A comment sample may help find candidate text; it does not establish the exact original comment when multiple rows match. The documentation also describes run-scoped anonymous author keys, not persistent viewer or author tracking.

## Static example: resolve a note without guessing an identity

All texts and references below are invented for illustration.

| Note | Available evidence | Decision |
| --- | --- | --- |
| A | Preview at 02:40, text mentions 03:12; exact comment found and its link copied | Record the comment link plus both video times |
| B | Preview fragment only; two retained rows contain the same phrase | Ambiguous; neither row establishes the original |
| C | Comment text and video URL but no specific comment link | Candidate only |
| D | Previously verified link now no longer resolves to the comment | Mark unavailable, not confirmed deleted or hidden |
| E | A video link that starts at 03:12 but no link to the comment | Moment reference only |

Keep research notes locally, retain the minimum evidence needed for the permitted task, and avoid adding author identifiers or joining anonymous keys across runs. If a comment is removed or inaccessible, respect that state. Do not reconstruct hidden content, circumvent visibility or access restrictions, or claim a note synchronizes likes to YouTube.

For the broader limitations of ranked comment samples, see the [comment sample boundaries guide](./youtube-tiktok-comment-sample-boundaries.md). This example is not a live fix for the YouTube UI, a browser extension, or an Actor run.
