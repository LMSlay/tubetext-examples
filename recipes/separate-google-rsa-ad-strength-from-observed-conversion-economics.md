# Separate responsive search ad strength from observed conversion economics

A responsive search ad with an Excellent Ad Strength rating can still be expensive to run. When evaluating a creative revision, distinguish the platform's asset-configuration feedback, actual serving status and realized results.

## Ad Strength is not a conversion result

[Google's responsive search ad strength guide](https://support.google.com/google-ads/answer/9921843?hl=en) explains that the rating helps identify improvements to the variety and relevance of assets and combinations. It does not directly determine whether an ad can serve, nor is it an input to Ad Rank or Quality Score. Keyword and asset changes may change the rating. Landing-page quality and offering quality are not measured by the rating itself.

Google publishes average observed improvements across advertisers; these are not guarantees for your own campaign. Separately verify policy and serving status, the exact ad group and revision history, and the actual conversion action. [Google's RSA best practices](https://support.google.com/google-ads/answer/6167122?hl=en) recommends evaluating wider campaign or ad group effects alongside individual-ad metrics.

## A fictional before and after

Suppose a store records these mature observations for the same purchase action and attribution settings over two comparable-length periods. The ad's rating improved from Poor to Excellent, and auction conditions, bidding and available traffic were not experimentally controlled.

| Measurement | Before | After |
| --- | ---: | ---: |
| Ad Strength | Poor | Excellent |
| Impressions | 40,000 | 60,000 |
| Clicks | 2,000 | 3,000 |
| Purchases | 200 | 230 |
| Ad spend | $2,000 | $3,450 |
| Click-through rate | 5.00% | 5.00% |
| Click-to-purchase rate (simplified) | 10.00% | 7.67% |
| Cost per purchase | $10 | $15 |

The purchase count increased by 15%, but spend rose 72.5% and average cost per purchase rose 50%. If every purchase provides $20 of contribution after product and other variable costs and before advertising, the modeled after-ad contribution falls from $2,000 to $1,150, a decrease of $850. Those are illustrative economics, not campaign receipts.

The descriptive difference is $1,450 additional spend and 30 more recorded purchases, or $48.33 per additional observed purchase. This is not causal incremental CPA: the two periods may differ in demand, traffic mix and other inputs. A proper controlled test with sufficient mature conversion volume is needed to assess causality. Do not equate an improvement in the diagnostic rating with paid-customer growth.

## Preserve the asset revision and context

Use a comparison record with:

- Ad group, ad identity, revision time, keywords and relevant asset inventory, including generated text when applicable.
- Ad Strength at the recorded time, current serving status and any actual restrictions.
- Destination and offer, purchase conversion definition, time window, spend and conversion maturity.
- Cost per acquisition and contribution where these are known. Compare ad group and campaign totals also; a change in allocation between ads can make one ad look better while the combined outcome worsens.

A public ad transparency snapshot can support a creative review of what appeared and the claims, copy or assets that were observed. It cannot reconstruct a competitor's complete private asset inventory, diagnostic strength score, bidding, conversions or profit. [TubeText's public advertising and creative tools](https://github.com/LMSlay/tubetext-examples) may help organize the observable material; they do not provide authenticated Google Ads diagnostic or business results.

This is a static guide. The fictional arithmetic passed 16 checks; no campaign, public ad collection, experiment or Actor was run.
