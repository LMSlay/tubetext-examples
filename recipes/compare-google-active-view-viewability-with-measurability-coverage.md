# Compare Google Active View viewability with measurability coverage

A video creative can have a better reported viewable rate and fewer confirmed viewable impressions at the same time. Before comparing hooks or pacing, separate the delivery measurement gap from the observed rate.

## Three denominators

Google Ads [Active View reporting](https://support.google.com/google-ads/answer/7029393?hl=en) and [measurement methodology](https://support.google.com/google-ads/answer/17262722?hl=en) distinguish measurable, confirmed viewable, and non-measurable impressions. For video, the standard visibility criterion is at least half the ad's area on-screen during at least two consecutive seconds of playback. That does not establish human attention, completion or purchase.

For a consistent format and date range:

- Measurability coverage = measurable impressions / all impressions.
- Viewable rate = confirmed viewable impressions / measurable impressions.
- Confirmed viewable share of delivery = confirmed viewable impressions / all impressions.

Unmeasurable delivery is unknown, not automatically non-viewable. Google notes that Demand Gen and most Video campaigns may display a dash for unsegmented viewability; check Ad Format segmentation before comparing.

## Fictional same-format comparison

| Metric | Creative A | Creative B |
|---|---:|---:|
| Total impressions | 10,000 | 10,000 |
| Measurable impressions | 9,000 | 4,000 |
| Confirmed viewable | 5,400 | 3,200 |
| Confirmed non-viewable | 3,600 | 800 |
| Non-measurable | 1,000 | 6,000 |
| Measurability coverage | 90% | 40% |
| Viewable rate among measured | 60% | 80% |
| Confirmed viewable share of total | 54% | 32% |

B's reported viewable rate is higher, yet A has more confirmed viewable impressions. If every unmeasured impression was either non-viewable or viewable, the possible physical viewable-share ranges would be 54–64% and 32–92% respectively. These are extreme logical bounds, not confidence intervals, predictions or corrected platform rates. They overlap, so the data do not identify which creative truly had the higher overall viewable share.

Suppose fictional total spend was $100 for A and $80 for B. Total spend divided by confirmed viewable impressions, scaled to 1,000, is $18.52 and $25.00 respectively. This is a custom descriptive cost measure, not a substitute for Google Ads' own viewable CPM or the cost of measurable inventory.

## Creative review checklist

1. Match campaign date window, ad format, audience and placement scope; preserve creative identifiers and versions.
2. Keep all three impression counts separate. If measured impressions are zero, the rate among measured impressions is undefined rather than zero.
3. Inspect differences in coverage and the documented segmentation before inferring an effect from the opening scene.
4. Review content (hook, offer, visual delivery, pacing) alongside authorized campaign reporting. Use appropriate outcomes, including conversion value or contribution margin where available, for business decisions.
5. Do not infer competitors' private impression counts, attention, costs or ROAS from a public creative library.

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) documents hook, offer, angle, CTA, script and shot-list analysis of supported public creatives. It can help formulate creative test hypotheses; it does not provide a competitor's private Active View data, prove audience attention or measure conversion lift. This static arithmetic example did not run an Actor or view an advertiser account.
