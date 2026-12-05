# Count timestamp mentions without calling them YouTube viewer retention

A timestamp in a public comment tells you where someone pointed. It doesn't tell you how many viewers reached that moment, rewound it, or stopped watching. [YouTube Studio's audience retention report](https://support.google.com/youtube/answer/9314415) is a separate video-level report based on viewing activity.

## A small example

In a fictional sample of 40 distinct comments on one upload, three comments refer to 02:00–02:29. One of those comments writes two timestamps inside that same window. Count **three comments mentioning the window out of 40 sampled**, not four mentions, three people, or 7.5% of viewers. A separate comment linking to a different video at 02:10 does not count.

1. Record the video ID, collection date, ordering if known, and the number of rows actually sampled. A cap or a partial fetch is not a census. The [official thread endpoint](https://developers.google.com/youtube/data/reference/rest/v3/commentThreads/list) supports ordering and pagination, so exports of the same video can contain different subsets.
2. Count a distinct comment once per window. Keep author identity and comment text out of the shared summary if the task only needs counts. Label missing coverage as unknown rather than zero.
3. Open the video to check what the window contains. Use the label **commented-on moment**. To claim a retention spike for your own video, use authorized analytics instead; public heatmaps and comment clusters don't establish an exact retention percentage or why viewers reacted.

[TubeText YouTube & TikTok Comments](https://apify.com/tubetext/youtube-tiktok-comments-api) documents capped samples and coverage indicators, and can report timestamp signals on supported videos. Its report is not the creator's private analytics. Inspect the coverage indicator and compare like-for-like samples. This is a synthetic example, not a collection run.
