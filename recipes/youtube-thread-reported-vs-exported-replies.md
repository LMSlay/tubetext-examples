# YouTube shows 42 replies. Why did the export return only five?

The reply count on a YouTube comment thread and the number of reply records in your export are different measurements. [Google's commentThread documentation](https://developers.google.com/youtube/data/reference/rest/v3/commentThreads) says its embedded reply list can contain only a subset. Five exported rows do not mean the other 37 replies were deleted.

**Fictional video thread**

| Evidence | Value |
| --- | --- |
| Reported reply count, `snippet.totalReplyCount` | 42 |
| Unique records returned under `replies.comments` | 5 |
| Report before follow-up | 5 retrieved; 42 reported; reply coverage not complete |

1. **Keep the parent identifier.** In a Google Data API thread response, use `snippet.topLevelComment.id` as the parent comment ID. Do not substitute a video ID, thread ID or author ID.
2. **Fetch replies separately when you need a complete list for that parent.** Use Google's [comments.list](https://developers.google.com/youtube/data/reference/rest/v3/comments/list) with `parentId`. Follow each `nextPageToken` until no token remains; count unique reply IDs. Thread pagination and reply pagination are separate. A successful first page is not the end of either list if a token remains.
3. **Record what was checked.** Preserve the parent ID, retrieval time, reported count, unique replies retrieved and whether pagination completed. Distinguish no replies reported, unavailable or disabled comments, and a partial fetch. If counts differ after pagination, record the discrepancy without guessing its cause: replies and visibility can change between observations.

This checklist is for public **video** comments. Google's [thread list documentation](https://developers.google.com/youtube/data/reference/rest/v3/commentThreads/list) describes separate access limits for posts. Do not assume the same procedure is available for every Community post.

[TubeText's YouTube and TikTok Comments API](https://apify.com/tubetext/youtube-tiktok-comments-api/input-schema) is useful for a bounded comment sample or optional analysis; do not assume it separately paginates all public replies for each parent. Use the official reply endpoint when the question calls for that traversal. [Check pricing](https://apify.com/tubetext/youtube-tiktok-comments-api/pricing) before any Actor run. TubeText Labs maintains the Actor. The example is synthetic; no live export was run.
