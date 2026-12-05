# Don't turn a YouTube public video-count change into an upload count

A channel's public video count is a snapshot. [YouTube's channel resource](https://developers.google.com/youtube/data/reference/rest/v3/channels#statistics.videoCount) excludes private and unlisted videos even for a channel owner. Subtracting two snapshots does not tell you how many files the creator uploaded between them.

1. Save the observation time and stable channel ID with the count. Label the difference `net change in public videos`, not `new uploads`.
2. If you need individual releases, keep the public video IDs from an explicitly scoped list and compare the lists separately. A bounded recent sample is not the full inventory; absent IDs might just fall outside the limit. Even in complete public snapshots, an ID first observed as public may have been uploaded earlier.
3. For an owned channel, use its authorized publication or upload history when the distinction matters. [YouTube's video resource](https://developers.google.com/youtube/data/reference/rest/v3/videos) distinguishes the published date and upload date in some privacy transitions. For another channel, leave unobserved upload times and reasons for disappearance unknown.

**Synthetic example:** A channel's video count goes from 100 to 101. Two previously unseen IDs are visible and an older public ID is no longer in a complete public snapshot. Record a net change of +1 and two observed arrivals to the public list, not “exactly one upload.” If you only have ten recent video rows, you cannot draw the same conclusion about the older ID.

[TubeText YouTube Channel Analytics](https://apify.com/tubetext/youtube-channel-analytics) documents a channel video count and configurable recent video sample. Keep them in separate columns when building a weekly sheet. The sample is not a private upload log. TubeText Labs maintains the Actor; no run was performed for this static example.
