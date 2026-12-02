# Compare YouTube Shorts starts without mistaking them for engaged views

Since March 31, 2025, [YouTube counts Shorts views](https://support.google.com/youtube/thread/333869549?hl=en&msgid=338491632) when playback starts or restarts, with no minimum watch time. The creator's [YouTube Analytics](https://developers.google.com/youtube/analytics/metrics#engagedViews) has an engaged-views metric. A public view counter is not a count of unique people and cannot supply another creator's engaged views.

| Fictional 7-day comparison | Public view increase | Owner's engaged views, if authorized |
| --- | ---: | ---: |
| Short A | 12,000 | 3,100 |
| Short B | 8,000 | 4,200 |

A leads on the change in the public counter; B leads on engaged views. These ranks answer different questions. This example does not measure unique reach, prove the hook caused a difference, or establish average viewing duration.

- Keep video ID, public counter, and observation timestamp. Use the difference between two snapshots for a window and mark a negative correction or missing snapshot instead of forcing a result.
- Compare similar video ages and equivalent windows. Do not read a series spanning the 2025 view-rule change as if the metric definition stayed constant.
- Use owner-authorized Analytics for engaged views and retention, with the same videos and matching dates. Leave a competitor's engaged views unknown. A like-to-public-view ratio is not a retention metric.

The [TubeText Shorts Scraper](https://apify.com/tubetext/youtube-shorts-scraper) documents public counts and publish time, not private owner analytics. Use it for a public shortlist, then check actual viewing behavior from your own analytics where available. Check [pricing](https://apify.com/tubetext/youtube-shorts-scraper/pricing) before running. TubeText Labs maintains the Actor. Figures are fictional; no Actor run or YouTube Analytics access.
