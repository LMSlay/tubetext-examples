# YouTube public views are not the Google Ads TrueView column

When shortlisting a competitor's video ad, the public counter is not proof that the same number of people chose to watch, and it doesn't show how many bought. On campaigns you own, separate **TrueView views**, **paid views eligible to contribute to the public count**, and **the total count displayed on YouTube**.

[Google Ads](https://support.google.com/google-ads/answer/2375431) documents different TrueView conditions by ad format. In skippable in-stream, watching 30 seconds, reaching the end of a shorter ad, or an eligible interaction can count. Bumper and non-skippable in-stream ads do not earn TrueView views, but can contribute to YouTube public views. [YouTube's engagement documentation](https://support.google.com/youtube/answer/2991785) distinguishes the public count from the ads measurement columns; the public watch-page total can include organic and eligible paid views.

## Fictional playback check

These rows illustrate individual playback events before validation, not campaign totals or a promise that any live counter increments immediately.

| Format and observation | TrueView under these conditions | What the public counter can establish |
| --- | --- | --- |
| Six-second bumper plays | No, this format does not earn one | Paid playback may contribute; not an organic-view signal |
| 20-second skippable in-stream ad plays for five seconds, then is skipped with no qualifying interaction | No | A change in the watch-page counter would not show completion |
| 20-second skippable in-stream ad plays to the end | Meets the watch-duration condition | Can't attribute a public total to this event or to paid traffic alone |

For your own campaign, record date range, video ID and format. Compare both Ads columns before comparing with YouTube Analytics for the same video. Expect differences in reporting and validation. Don't subtract public totals from the TrueView column to estimate organic traffic, and use separately verified conversion or order data for outcomes.

The [TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) is for examining the creative, such as the hook, script or CTA from supported sources. It does not expose a competitor's private campaign columns, orders or spend. These examples are synthetic; no campaign or Actor was run.
