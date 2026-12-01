# Don't add per-video unique viewers to estimate a YouTube channel audience

Two videos can reach the same people. [YouTube's unique viewers help](https://support.google.com/youtube/answer/7577916) explains that a person who watches two videos can count once on each video, but once in the channel's estimate for the same time window.

| Fictional example, same period | Unique viewers |
| --- | ---: |
| Video A | 80 |
| Video B | 70 |
| People who watched both in this simplified example | 50 |
| Distinct viewers of A or B | 100 |

Adding the video rows gives 150 video-level viewer counts, not 150 people. The overlap is known in the example only; public view totals cannot tell you the overlap. A sum across your sample also cannot recover the channel estimate: the channel includes other videos and YouTube's values are estimates.

1. For your own channel, get the channel-level **Unique viewers** estimate from YouTube Studio Advanced mode for the period you want. YouTube documents windows of up to 90 days for this estimate. Keep channel-level and video-level results separate.
2. On Shorts, YouTube says its unique viewer estimate uses engaged views. Do not substitute raw public views, which have a different definition. If comparing public view trends, also record [changes to the counting method](youtube-weekly-views-co-viewing.md).
3. In a competitor report, use columns such as platform, source, metric, date window, and observation time. Leave private metrics unknown, not zero. Don't sum unique viewers across platforms or treat the number of comment authors as a substitute.

[TubeText YouTube Channel Analytics](https://apify.com/tubetext/youtube-channel-analytics) documents public channel and video statistics. Use them as public observations, not as a replacement for the channel owner's unique viewer estimate. Check its pricing before any run. TubeText Labs maintains the Actor. This is a fictional worked example; no Studio account, live report, or Actor run was used.
