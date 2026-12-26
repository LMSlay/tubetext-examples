# Check break-even acquisition cost before switching from static to video ads

Cheaper purchases in an ad dashboard are useful only if the orders cover the costs of acquiring and serving them. Replacing a static image with UGC or AI video can change clicks and order cost, but it cannot guarantee profitable economics.

## 1. Check the denominator before comparing creatives

In a [December 2026 advertiser discussion](https://www.reddit.com/r/FacebookAds/comments/1yrjq2s/static_ads_slowing_down_should_i_try_ugc_or_ai/), the seller reported a $20 product and a sharp increase in acquisition cost, with most spending concentrated in two ads. Other participants disagreed over whether the click-through rate was the problem. The actual basket value, validated purchase count, profit and test results were not supplied. Do not diagnose the account from these numbers alone.

For each cohort or creative test, record:

- The actual ad spend and any incremental creative production costs.
- The event definition and order population: a purchase event is not necessarily a unique, completed, first-time customer order.
- Verified order IDs, net receipts after discounts and refunds, and actual fulfillment, product, platform, payment, customer-service and other incremental costs. Allocate costs consistently, including returns and lost product or shipping costs; avoid counting a refunded amount twice.
- The reporting window and account currency, placement, offer, audience, and conversion definition.

[Meta's reporting guidance](https://business.secure.facebook.com/business/shopping/blog/Troubleshoot-differences-in-Ads-Manager-and-third-party-reporting) recommends aligning attribution windows, time zones, and whether conversions are recorded by sale date or exposure date. It also explains that reporting systems can define and value events differently. Attributed purchase events do not by themselves establish incremental sales.

## 2. Calculate a contribution-based break-even point

Use one consistent cost basis and one defined cohort.

```text
First-order contribution per verified customer
    = (net receipts - modeled non-ad incremental costs) / verified acquired customers

Effective acquisition cost
    = (ad spend + allocated creative production cost) / verified acquired customers

First-order contribution after acquisition
    = first-order contribution - effective acquisition cost
```

The contribution is the maximum acquisition cost for a first-order break-even in this simplified model before other overhead. If the verified customer denominator is zero or unknown, acquisition cost is undefined, not zero. A product's displayed price is not average net order value; use actual basket receipts.

### Fictional USD example: 10 verified customers per scenario

| Scenario | Net receipts/customer | Non-ad cost/customer | Ad + creative spend total | Effective acquisition cost | Contribution after acquisition/customer |
|---|---:|---:|---:|---:|---:|
| A: static, original basket | $20 | $11 | $170 | $17 | −$8 |
| B: video, same basket | $20 | $11 | $120 | $12 | −$3 |
| C: video, different basket | $35 | $17 | $120 | $12 | +$6 |

A and B have a $9 acquisition break-even. Video B lowers acquisition cost by $5 but still loses $3 per customer before fixed overhead. C changes the product mix, so the difference from B is not evidence of a video-format effect. If an independently verified repeat-purchase cohort later adds $5 net contribution per acquired customer, example B could become +$2 over that defined longer horizon. Do not assume repeat purchases, extrapolate them from engagement, or spend based on an unvalidated lifetime-value estimate.

## 3. Decide what to investigate next

- If cost per impression or click increases, examine the delivery and audience context before blaming the creative.
- If clicks are adequate but completed orders fall, inspect the same landing page, availability, shipping estimate, final price and checkout conversion for the corresponding window.
- If orders are cheaper but remain below a contribution break-even, review unit economics, not just format.
- When comparing formats, isolate the creative variable with a capped, approved test and consistent offer, measurement and exposure conditions. Record creative production cost even if the platform reports only media spend. Separate observed reporting changes from causal lift.

## 4. Where public ad research fits

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer/output-schema) provides structured hook, angle, offer, CTA and script analysis of supported public video ad sources. It can help identify different messages to test, subject to permitted data use. It skips unsupported/static creative analysis and does not access the advertiser's private spend, purchase events, settlement, basket contribution, inventory or repeat-customer economics. A public creative is evidence of what was presented, not what converted.

This recipe uses static fictional arithmetic only; no Actor, ad campaign or financial transaction was executed. Review the [current Actor pricing](https://apify.com/tubetext/video-ad-analyzer/pricing) before optional execution.
