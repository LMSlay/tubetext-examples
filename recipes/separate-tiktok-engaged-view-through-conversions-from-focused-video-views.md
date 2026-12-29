# Separate TikTok engaged-view conversions from focused video views

A creative analyst may see a high six-second focused-view count and a large number of attributed conversions. Those columns answer different questions; a playback or interaction event does not by itself prove a purchase or the influence of a specific hook.

[TikTok's engaged view-through attribution documentation](https://ads.tiktok.com/resources/help/article/about-engaged-view-through-attribution) describes qualifying watch duration (at least six seconds, or completion of a shorter video) and a subsequent conversion credited under the configured window. The [EVTA reporting guide](https://ads.tiktok.com/resources/help/article/how-to-view-engaged-view-through-attribution-evta-conversions?lang=en-GB) distinguishes the no-click path from click attribution. The platform's [video play metric definitions](https://ads.tiktok.com/resources/help/article/video-play?trk=article-ssr-frontend-pulse_little-text-block) define a six-second focused view using qualifying playback or an early eligible engagement. Focused-view columns are available only with supported focused-view products, while EVTA is available for specified conversion objectives; do not assume both columns are present in the same campaign. Do not substitute this view metric for conversion data.

## Keep the measurement basis visible

- Content evidence: creative identifier/revision, opening cut and hook timestamp, video duration, CTA and landing page reference.
- View evidence: impression/session count, metric name and exact reporting scope. Do not treat video plays as unique people.
- Outcome evidence: the event type (such as purchase or lead), attribution model, click and view windows, reporting/date basis, spend, and retained conversion breakdown from authorized Ads Manager exports.

Compare the same objective, event type, time zone, and attribution settings. A six-second focused view is not necessarily six seconds of actual playback. Even qualifying playback does not guarantee a later conversion. A reported conversion remains an attributed event, not causal proof or independently verified revenue.

## Fictional comparison (hypothetical matched reports, not an Ads Manager export)

| Same-budget creative | A | B |
|---|---:|---:|
| Spend | $120 | $120 |
| Focused-view metric | 1,500 | 1,200 |
| Click-attributed purchase events | 8 | 10 |
| Engaged-view-attributed purchase events | 6 | 2 |
| Other view-attributed purchase events | 2 | 1 |
| Reported total attributed purchase events | 16 | 13 |

A's modeled cost per attributed purchase is $7.50; B's is approximately $9.23. On click attribution alone, A is $15 and B is $12. This shift in ranking is not proof of which creative causes more incremental sales. The toy breakdown assumes mutually exclusive reported buckets that reconcile to the totals. In a real report, do not add overlapping windows, repeated breakdowns, or extra view columns to an already inclusive conversion total. If a breakdown is unavailable, mark it unknown rather than assigning it to a view type.

The appropriate next check is whether differences persist in a controlled test with a consistent attribution window and separately measured business outcome. Reconcile actual orders, returns and costs from authorized first-party records where applicable before claiming profitability.

[TubeText Video Breakdown AI](https://apify.com/tubetext/video-breakdown-ai) can help examine authorized creative content and identify timestamps, not provide private delivery metrics, identify EVTA events or prove conversion lift. This static fictitious example is not an ad test or an Actor run. Related: [six-second view vs duration](tiktok-six-second-view-vs-watch-duration.md) and [creative coding vs measured lift](separate-video-creative-coding-from-measured-brand-lift.md).
