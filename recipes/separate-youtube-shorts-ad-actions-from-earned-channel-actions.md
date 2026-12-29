# Separate actions on a YouTube Shorts ad from earned actions on linked channels

A short-video ad can show a strong call to action and receive a large number of interactions. The public creative itself does not establish how many later subscriptions, likes or website purchases it caused.

## Keep the sources separate

- **Direct Shorts ad actions:** Google Ads describes separate likes, comments and shares recorded through the Shorts player's interaction panel. These are ad-side engagement metrics.
- **Earned actions:** Google Ads reports subsequent eligible YouTube activity on linked channels within a seven-day interval following an initial ad view. These may concern another linked channel, not only the original ad's channel. Repeated views of the same video by one person do not multiply earned views, but views of different eligible videos may count separately.
- **Public YouTube observations:** Public counters, comments and video descriptions are a separate evidence set. A Shorts public view and an earned view have different eligibility, including the handling of short playbacks/replays.
- **Business results:** Use a separately authorized conversion report or controlled experiment for purchases, leads or incremental lift. A subscription or share is not a sale.

Google's [metric definitions](https://support.google.com/google-ads/answer/2375431?hl=en) and [linking documentation](https://support.google.com/google-ads/answer/3063482?hl=en) describe the conditions. Before comparing, record date range, timezone, format, report scope, authorization and the metrics the report actually exposes. Do not change privacy settings or request broader access just to fill a report.

## Static example

These are invented values for two ad variants within the same owner-authorized campaign reporting scope. Assume their report dates and follow-up status have been aligned.

| Metric | Variant A | Variant B |
|---|---:|---:|
| Ad spend | $120 | $120 |
| Reported impressions | 20,000 | 20,000 |
| Reported direct Shorts-panel likes | 180 | 100 |
| Reported earned likes | 22 | 40 |
| Reported earned subscribers | 6 | 12 |

A leads on direct likes: 9 per thousand impressions, versus B's 5. B leads on reported earned subscriptions: 12 versus 6. A's spend divided by its reported earned subscriptions is $20; B's is $10. This is a descriptive cost-per-reported-action calculation, not a billing event, customer-acquisition cost or proof of incremental subscriptions.

Do not add the likes and earned likes into a combined unique user count; the reports do not establish their overlap. Do not add subscription and like counts and call the sum unique engaged people. If Variant B's earned-action field is absent instead of 12, show **unknown** and suppress the cost-per-action calculation; a genuinely reported zero would mean a zero count, but still has no finite cost-per-action.

## Creative review workflow

1. Save the exact authorized video revision and applicable ad ID. Use [Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) to review hook, script, shot sequence, offer and CTA from allowed source videos. The documented [input](https://apify.com/tubetext/video-ad-analyzer/input-schema) accepts ad sources or video links; the [output](https://apify.com/tubetext/video-ad-analyzer/output-schema) describes creative content, not an advertiser's private Google Ads metrics.
2. Label every creative observation with its source/revision. Make hypotheses about panel engagement versus later channel engagement separately, such as an interactive prompt versus a clear reason to watch another relevant video.
3. Export the two types of metrics from the authorized report only. Allow for the earned-action observation window and reporting lag; dates used for ad views and subsequent actions must not be silently conflated.
4. Check channel linking and engagement permission if earned fields are missing. Reporting can be restricted when personalized ads are disabled; channel-level attribution may also be unavailable for a mixed set of linked channels. Mark those cases unavailable rather than zero, and do not change settings. For an unrelated competitor, private earned-action numbers remain unknown.
5. Compare like-for-like formats and windows. Keep actual spend, the reported performance metrics and the creative descriptors separate. Validate sales and incremental lift with appropriate separate evidence.

The example is a static reporting exercise, not a live campaign, a tested integration, an observed ad result, or an estimate of the competitor's sales.
