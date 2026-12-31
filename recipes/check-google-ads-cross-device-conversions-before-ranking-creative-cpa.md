# Check Google Ads cross-device conversions before ranking creative CPA

When joining creative tags with a Google Ads performance export, avoid adding a diagnostic conversion column to a total that already includes it. This can reverse your creative ranking.

## Match the reporting definition

The [Google Ads API field reference](https://developers.google.com/google-ads/api/fields/v24/campaign) explicitly describes cross-device conversions as included in `all_conversions`. The [Google Ads conversion reporting guide](https://support.google.com/google-ads/answer/6270625/) explains that the cross-device metric can include changes of browser on the same device as well as journeys involving distinct devices. Reporting can combine observed and modeled conversions, and attribution can assign fractional credit.

Do not calculate `all_conversions + cross_device_conversions`. Also do not assume every cross-device conversion belongs to one selected primary action. Align the action, reporting date basis, attribution settings, currency and scope first.

## Worked example (synthetic)

Assume two nonoverlapping ad rows, the same purchase conversion action, the same attribution and date definitions, and $600 spend each.

| Metric | Ad A | Ad B |
|---|---:|---:|
| Cost | $600 | $600 |
| All conversions for selected purchase action | 60 | 75 |
| Cross-device conversions for same action | 30 | 5 |
| Correct cost / all purchase conversions | $10.00 | $8.00 |
| Incorrect cost / (all + cross-device) | $6.67 | $7.50 |
| Cross-device share of all purchase conversions | 50.00% | 6.67% |

The erroneous formula picks A; the consistent conversion denominator favors B. For these disjoint total rows, the combined cost per attributed purchase conversion is 1,200 / 135 = $8.89. Cross-device contribution is 35 / 135 = 25.93%, rather than 35 new purchases to add to 135.

Counts are attribution measures, not necessarily unique orders or customers. If you care about actual purchases, reconcile with authorized order data separately; neither column guarantees realized revenue.

## Which device?

[Google Ads All conversions help](https://support.google.com/google-ads/answer/3419678?hl=en) notes that a Device breakdown assigns a cross-device conversion to the device associated with the click. A hypothetical mobile click followed by desktop checkout is therefore reported under mobile for that breakdown, not as a desktop checkout count. Do not interpret these rows as the place where checkout happened or infer a customer's identity.

## Checklist before joining creative analysis

1. Export your own account's campaign/ad and creative identifiers, cost, conversion action, chosen conversion columns, date basis, currency and report timestamp. Record the conversion action's counting and attribution settings.
2. Compare metrics at the same aggregation level. Do not copy an unsegmented spend total into every conversion-action row and then sum it. Confirm supported segmentation in the current report/schema.
3. Keep cross-device share as a separate diagnostic if its scope matches. A zero total means CPA and share are undefined; missing/suppressed values stay unknown. Do not replace missing cross-device data with zero.
4. Verify your own mapping from media versions to ad identifiers; if an asset is reused or selected dynamically, do not assume the same creative means one ad row or that an asset owns the whole ad's CPA.
5. Tag the hook, offer, CTA and structure from the actual video. Use comparable owned performance rows to test these creative hypotheses; do not infer successful elements solely from attribution counts.

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) documents creative tags and structured breakdowns for supported ad videos and datasets. It does not access competitors' private conversion metrics, link identities across devices, or guarantee profitable ads. Review the separate analysis, lookup and start fees before running. This example uses fictional numbers, not an actual account export or Actor run.
