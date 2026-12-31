# Resolve overlapping Google Ads conversion value rules before ranking creatives

Two campaigns may generate different reported conversion value even when a creative's purchase prices and its customers' buying behavior are unchanged. A rule can change the value reported and used for value-based bidding. Do not stack every rule a conversion appears to match.

## Confirm precedence first

Google Ads [value-rule setup guidance](https://support.google.com/google-ads/answer/10520348?hl=en_US_US) specifies that one rule applies to a conversion. For geographic rules, the more specific location takes precedence. Audience rules use the documented audience hierarchy, then tie-breaking rules; do not apply every eligible audience's multiplier. A rule may also require both primary and secondary conditions. Check your actual rule set and scope, rather than assuming that the largest multiplier always wins.

For this example, assume two compatible location-only purchase rules in one account, with no other applicable adjustment:

- United States: multiply original conversion value by 2.
- California: multiply original conversion value by 0.8.

For a $100 original California conversion, report $80, not $160 (multiplying both rules) or $200 (choosing the largest multiplier). Outside the US, neither rule applies. These fictional factors are not a suggested geographic bidding policy.

## Invented campaign report (USD)

The two cohorts have the same reporting window and conversion action, with $100 ad spend each. Assume original conversion value represents purchase revenue signals, and there are no lifecycle or other adjustments.

| Cohort | California original | Other US original | Outside US original | Original total | Value after rules |
| --- | ---: | ---: | ---: | ---: | ---: |
| A | $200 | $100 | $0 | $300 | $360 |
| B | $0 | $180 | $40 | $220 | $400 |

A yields ($200 × 0.8) + ($100 × 2) = $360. B yields ($180 × 2) + $40 = $400. Ranking by adjusted value per ad dollar puts B ahead (4.0× versus 3.6×); ranking by original value per ad dollar puts A ahead (3.0× versus 2.2×). Incorrectly stacking the rules would give A $520, a different ranking for the wrong reason.

Google's [value-rule reporting guide](https://support.google.com/google-ads/answer/10519848?hl=en) describes the **Conversions → Value rule adjustment** segmentation. With the same scope, reconcile the two original-value buckets and the net adjustment:

| Cohort | Original value, rule applied | Original value, no rule applied | Net location adjustment | Reported total |
| --- | ---: | ---: | ---: | ---: |
| A | $300 | $0 | +$60 | $360 |
| B | $180 | $40 | +$180 | $400 |

The net adjustment may combine increases and decreases; it is not additional collected revenue. In this example A contains a $40 decrease and a $100 increase, even though the net adjustment is positive. Use the matching primary or all-conversion column and don't mix that denominator with a different report or add adjustments a second time.

## Build the creative comparison separately

Retain the exact creative ID/revision where known, market, targeting and conversion scope, rule definitions and dates, original and adjusted values, and spend. Compare equivalent cohorts; a public ad's display region is not evidence of the advertiser's bid rules. Reconcile actual revenue and refunds to your authorized commerce ledger where available; original conversion value can itself be an estimate or business-value signal, not profit. A rule-weighted difference is neither proof of a better hook nor a causal creative experiment.

The [TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer/output-schema) documents optional hook, angle, offer, CTA, creative identifiers and shot details for supported input. Use these observations to code a creative shortlist; it cannot recover competitors' private campaign reports, conversion value rules, spend or cash collections. This is a static fictional example, not a campaign change or Actor run.

Sources checked 2026-12-31: [Google Ads setup and overlapping-rule precedence](https://support.google.com/google-ads/answer/10520348?hl=en_US_US), [conversion value rules report](https://support.google.com/google-ads/answer/10519848?hl=en), [conversion value rules overview](https://support.google.com/google-ads/answer/10518330?Hl=en).
