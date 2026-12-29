# Compare YouTube ad quartiles without mixing player starts and impressions

When a team reviews a short ad, it is tempting to multiply completion percentages by thumbnail impressions and call the result the number of completed views. That may combine two different populations.

## Establish the denominator

[Google Ads Help](https://support.google.com/google-ads/answer/2375431) describes its video playback quartiles as shares of player initiations. An in-feed thumbnail exposure and the subsequent watch-page playback are different events. A qualifying click can also count as a TrueView view without full playback. Google describes quartiles as directional diagnostics, not a way to reproduce view counts.

The [Google Ads API v24 video field reference](https://developers.google.com/google-ads/api/fields/v24/video#metrics.video_quartile_p100_rate) uses impression-based wording for the quartile rates. Preserve the original report surface, field name and format; do not silently assume that an API column and a dashboard export expose the same denominator. If the denominator for an export cannot be established, mark derived counts unknown. This example uses the Help-described player-start definition only.

## Fictional report receipts

Two invented 40-second assets have the following **known** counts; this is not a Google Ads export.

| Format | Impressions | Eligible player starts | 25% | 50% | 75% | 100% | Qualifying TrueView views |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| In-feed | 1,000 | 100 | 80 | 60 | 40 | 20 | 100 |
| Skippable in-stream | 1,000 | 1,000 | 800 | 600 | 400 | 200 | 450 |

The two playback cohorts have identical cumulative quartiles: 80%, 60%, 40%, 20%. Yet completions relative to showcased impressions are 2% and 20% respectively in this synthetic ledger. TrueView rates are 10% and 45%, not either completion rate. In the second row 400 reached 30 seconds; another 50 qualifying interactions did not reach that point. In the first row all 100 clicked through to the watch page. These event assignments are deliberately simplified.

Using the known player-start counts, the pooled completion percentage is 220 / 1,100 = 20%. A granularity change, a new asset revision, or partially reported player starts can invalidate this calculation; keep a separate unknown cohort rather than guessing. For example, 1,000 impressions and a 20% rate alone do not establish 200 completions under the player-start definition.

## Turn an observed interval into a creative question

For a 40-second cut, 25% means 10 seconds, not the first three seconds of the hook. The fictional fall from 80% to 60% places the loss somewhere between 10 and 20 seconds. It does not prove one spoken claim caused the loss. For a 20-second cut, the same two boundaries are 5 and 10 seconds; matching quartile labels is not matching elapsed time.

1. Keep creative ID, asset revision, duration, format, report surface, date range and metric definition together.
2. Match the visible and spoken events against actual timestamp intervals. Note skip controls and changes in delivery context before hypothesizing a problem.
3. For your own ads, retain authorized campaign metrics on a separate table. Reconcile same-format, same-duration and same-window observations before comparing outcomes; if a control is unavailable, say so.
4. Use a matched creative experiment to investigate a proposed change. Playback completion is not revenue, conversion or customer acquisition evidence.

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) describes supported public ad creative, including script, hook, CTA and shots. Use these descriptions as references to review against the exact video. The Actor does not supply private Google Ads quartiles, campaign spend or advertiser conversion outcomes. For competitor assets, leave such columns unknown unless you have authorized evidence. All counts above are synthetic; no Actor, campaign or paid analysis was run.
