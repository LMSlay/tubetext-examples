# Why a public YouTube subscriber export shows zero growth

A constant public subscriber count does not establish zero net subscribers. YouTube's [channel data reference](https://developers.google.com/youtube/data/reference/rest/v3/channels#statistics.subscriberCount) documents rounding down to three significant figures. For example, in the 10,000–99,999 range, the public value can stay the same until another 100-subscriber boundary is crossed. [YouTube Help](https://support.google.com/youtube/answer/6051134) lists the display steps and explains how to check your own channel in Studio.

## Work with ranges, not invented precision

For two observations from the same correctly identified channel and the same 100-subscriber step:

| Public observations | Possible underlying counts before → after | Net change supported by the rounding alone |
| --- | --- | --- |
| 12,300 → 12,300 | 12,300–12,399 → 12,300–12,399 | −99 to +99 |
| 12,300 → 12,400 | 12,300–12,399 → 12,400–12,499 | +1 to +199 |

These are arithmetic bounds, not estimates for a real channel. The first pair could reflect +83 subscribers or a loss. The second pair crossed a boundary but did not necessarily gain exactly 100. If a comparison crosses a digit threshold, determine each row's display step separately. If a value is missing, leave the delta unknown rather than filling in zero.

1. Match snapshots by stable channel ID when available and preserve source, displayed value and capture time.
2. Report a public step or range. Don't allocate the step across days as if you had a daily growth feed. Use authorized Studio analytics for reporting about your own channel.
3. If you already use [TubeText YouTube Channel Analytics](https://apify.com/tubetext/youtube-channel-analytics), the product documents rounded subscriber figures and optional Social Blade data. A second rounded source is not a way to recover the exact count. Compare recent upload frequency or observed views separately when evaluating a channel.

Synthetic example only; no channel analytics, private account, or Actor run was used.