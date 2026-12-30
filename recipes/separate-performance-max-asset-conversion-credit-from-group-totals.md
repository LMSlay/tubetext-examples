# Google Ads Performance Max: don't add video-asset conversion credit to headline credit

Creative teams often join an asset report with a library of video scripts and hooks. Adding the conversion or value columns across all creative elements can inflate results, even if each asset row is individually correct.

[Google's Performance Max conversion reporting guidance](https://support.google.com/google-ads/answer/15235796?hl=en) explains that conversion credit is attached to each participating asset rather than divided into a separate share per component. Google [also cautions](https://support.google.com/google-ads/answer/16259414) that related asset-level delivery and cost metrics may not sum to higher-level totals. Asset-level ratios are directional because elements serve in combinations.

## Invented same-scope example

Assume one group with an owner-authorized report, one conversion action, and one matching period. For simplicity, every served converting combination has one of two video assets and the same headline. The rows below omit all other elements; they are illustrative credit rows, not an actual Google account export.

| Asset | Creative note | Credited conversions | Credited conversion value |
|---|---|---:|---:|
| Video A | Demonstration first | 12 | $360 |
| Video B | Problem first | 8 | $240 |
| Headline H | Shared headline | 20 | $600 |
| Video C | Uploaded, not served in this fixture | 0 | $0 |
| Arithmetic sum of these rows | **Not group totals** | 40 | $1,200 |

The corresponding group-level report records 20 conversions, $600 conversion value and $150 cost. The actual group-level arithmetic in the example is:

- CPA = $150 / 20 = $7.50, not $150 / 40 = $3.75.
- ROAS = $600 / $150 = 4.0, not $1,200 / $150 = 8.0.

The fact that the two video rows happen to sum to the group total is a construction of this fixture, not a general reconciliation rule. Multiple assets, missing metrics, other formats, campaign scope and reporting eligibility can change coverage. Do not subtract asset rows to fabricate unique conversions, and do not treat conversion value as audited revenue or profit.

## Creative analysis workflow

1. Export the asset and group reports from the advertising account you are authorized to use. Match group identity, date range, currency, conversion action and attribution settings. Keep missing or unserved rows distinct from observed zero-result rows.
2. Maintain a separate creative evidence table (stable asset ID, authorized media URL, video version, observed hook, offer and CTA). Do not join a library creative ID to an account asset ID on title alone.
3. Treat the credited rows as diagnostics. A higher observed count may reflect delivery opportunity or the other elements served with that video. A zero may be an eligible but unserved asset, not evidence that the hook failed.
4. Use the matched higher-level report for outcome totals. If comparing hooks, define an authorized experiment with comparable offers, inventory, audience and attribution instead of assuming this table identifies causal winners.

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) and its [input schema](https://apify.com/tubetext/video-ad-analyzer/input-schema) describe an existing tool for analyzing available authorized videos, including creative hooks, scripts and CTAs. A creative description or competitor-library video is not that advertiser's private conversion data and does not establish causal lift. This example does not fetch private campaign metrics or run a test campaign, an Actor, or a performance experiment.
