# Compare video breakdown prices using your clip mix

A lower per-video headline can cost more for a batch if it includes fewer minutes per clip. Compare on the same durations, plan, and number of billed starts before committing a queue.

Here is a hypothetical batch of 10 successful breakdowns with one start per provider, using the Apify Free-plan event rates listed on December 9, 2026. Clips are exactly 1:00 or 3:00. No proxy traffic, backups, failed downloads, or cross-video add-ons are assumed. ApiMy uses its documented default 1 GB run.

| Batch | TubeText | ApiMy |
| --- | ---: | ---: |
| Ten 1-minute clips | $0.30005 | $0.22050 |
| Seven 1-minute clips and three 3-minute clips | $0.30005 | $0.29250 |
| Six 1-minute clips and four 3-minute clips | $0.30005 | $0.31650 |

[TubeText’s Free rates](https://apify.com/tubetext/video-breakdown-ai/pricing) list $0.030 per breakdown and $0.00005 per start. Its [pricing notes](https://apify.com/tubetext/video-breakdown-ai#pricing) include the first three minutes. [ApiMy’s rates](https://apify.com/apimy/video-breakdown-ai/pricing) list $0.022 per breakdown, $0.012 per extra minute, and $0.0005 for the assumed start. Its [pricing notes](https://apify.com/apimy/video-breakdown-ai#pricing) include the first minute, so each 3-minute clip adds two chargeable minutes to this estimate.

Start with a duration list from your queue. Apply each provider’s rounding per clip, then add starts and any events that apply to your input and settings. Finally, match the bill to the number of reports you can actually use. The table shows where the cheaper estimate changes in this example; it is not a benchmark of output quality, latency, or actual invoices. TubeText Labs maintains the TubeText Actor. No runs were started for this comparison.
