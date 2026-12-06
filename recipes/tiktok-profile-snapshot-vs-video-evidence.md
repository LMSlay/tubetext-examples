# Keep a TikTok profile snapshot separate from one video's evidence

When someone shares a TikTok URL, keep the shared post as the primary record. Profile details and recent posts may be useful context, but they were observed later and don't describe what the selected video said or how the author looked when it was posted.

## Record the time and scope of each observation

| Record | Synthetic observation | What to retain |
| --- | --- | --- |
| Shared post, created Monday | 312 views when checked Tuesday | Exact video ID as text, post URL, created time if supplied, observed time and per-video count |
| Same video's text | Description says “Full recipe in my bio”; the speech gives two ingredients | Store post description and speech transcript separately; attach transcript to the exact video |
| Author profile, checked Tuesday | Display name and 8,100 followers | Observed time and an authorized stable account identifier if available; not a Monday estimate |
| Separate recent post | The latest upload says “Part 2” | Its own video ID and description; don't replace the selected clip's text |

If a share resolves to a profile rather than a post, classify it separately rather than choosing the latest video on the user's behalf. Preserve a permitted missing/private result separately from a confirmed zero count. Don't overwrite an older profile observation when refreshing it, and don't backfill historical creator metrics using the current page.

[TikTok's video object documentation](https://developers.tiktok.com/doc/tiktok-api-v2-video-object/) distinguishes the video's ID, creation time, description and view count. The [user info documentation](https://developers.tiktok.com/doc/tiktok-api-v2-get-user-info/) shows separate profile and stats fields with permissions. Public pages and authorized API responses need not expose the same details; don't try to work around restricted access.

Maintained by the author of the [TubeText TikTok Transcript Actor](https://apify.com/tubetext/tiktok-transcript). Use the transcript output to describe the selected video's speech or caption text, not as an archive of profiles, follower counts or unrelated recent posts. This is a synthetic example, not a completed scrape or access test.
