# YouTube comment export: a thread is not a complete reply list

I maintain TubeText. These example counts and IDs are synthetic. No comments API or Actor was run.

A top-level YouTube comment can have 12 replies while its thread response includes only five reply texts. Don't summarize the five as the whole conversation or count the other seven as blank. [YouTube's thread reference](https://developers.google.com/youtube/data/reference/rest/v3/commentThreads) explains that embedded replies can be a subset.

| Synthetic value | Use it for |
| --- | --- |
| Thread resource ID `thread-A` | Identifying the returned thread |
| `snippet.topLevelComment.id` = `comment-B` | Parent key for retrieving replies |
| `snippet.totalReplyCount` = 12 | Reported reply count, excluding the top-level comment |
| `replies.comments` has 5 items | Text coverage is five replies, not twelve |

1. If you only need a sampled conversation, keep both counts and state that the reply text is incomplete. If you need the full list available to your authorized request, call [`comments.list`](https://developers.google.com/youtube/data/reference/rest/v3/comments/list) with `parentId` set to the **top-level comment ID** (`comment-B` in this example), not the video ID or the thread resource ID.
2. Follow `nextPageToken` on that reply endpoint, deduplicate by reply ID and retain the parent ID. Avoid appending the embedded reply texts a second time when the lookup returns the same replies. This is separate from paging through the video's top-level threads.
3. If the final number of retrieved replies differs from the thread's reported count, save both counts and observation times. Report only what the access and response actually returned; comments can change between requests.

[TubeText's YouTube and TikTok comments Actor](https://apify.com/tubetext/youtube-tiktok-comments-api) can return comment samples or analysis according to the documented product options. A sample isn't evidence of complete YouTube reply pagination. Use existing output if it meets your goal; check its [pricing](https://apify.com/tubetext/youtube-tiktok-comments-api/pricing) before starting a new run.
