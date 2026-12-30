# Separate Performance Max product reporting expansion from ad impression growth

If a retail dashboard shows more product impressions after the Google Ads reporting transition, check what the report includes before calling the jump a creative winner. More recorded product appearances are not necessarily more ad displays, orders or revenue.

## What changed on June 15, 2026?

Google's [April 30 product reporting announcement](https://developers.google.com/ads/blog/posts/2026/04/product-reporting-changes-for-google?hl=en) describes a transition beginning June 15, 2026:

- Additional Performance Max networks began entering product reporting through `shopping_performance_view`. The announcement warns of a possible one-time rise in reported figures.
- For Video, Demand Gen and App campaigns, `shopping_product` gained cost and conversion metrics beyond its earlier limited coverage.
- Expanded data applies from the transition date onward, not retroactively to earlier event dates.

Treat June 15 as the announced start of the reporting change, not proof that every account or every row switched at the same instant. Recheck the actual export coverage and exact request. Dates before June 15 cannot be assumed to have the expanded data just because they are queried with a newer API version.

The [v26 shopping performance field reference](https://developers.google.com/google-ads/api/fields/v26/shopping_performance_view) explains the measurement difference: product impressions and clicks concern the displayed merchandise while campaign-level values describe the ad. A single ad format may include multiple products or none. Merchant Center dimension values in the product report reflect their state at event time, not necessarily today's feed description.

## Audit three distinct layers

1. Preserve the product report's account, Merchant Center product identifier and relevant event-time dimensions, campaign, network, date range, metrics and API version. Label the first observed day of expanded reporting. Do not fill unreported prior network rows with zeros.
2. Independently retain the campaign/channel export for comparable metrics and conversion actions. The [campaign-level Performance Max guide](https://developers.google.com/google-ads/api/performance-max/campaign-reporting) describes reporting by network, video usage and product-data usage. These report dimensions do not identify a particular displayed hook or video revision by themselves.
3. Keep the actual creative asset observation and the product display observation separate. One creative may show several products, and a given product may appear across multiple creatives. Use exact authorized asset/version evidence and matching placement context before examining creative outcomes. Do not join every product to every video in a campaign and multiply its metrics.

## Worked example (invented records, not an account export)

Assume two comparable days from the same campaign, one before and another after the transition. Suppose the older report demonstrably included a common network group, and the newer report includes a separate group that was absent previously. For this toy example only, the group-level impressions can be matched.

| Metric / scope | Before | After |
|---|---:|---:|
| Common-scope product impressions | 800 | 800 |
| Newly reported network product impressions | not available | 400 |
| Published product impression subtotal | 800 (limited scope) | 1,200 (expanded scope) |
| Independent campaign ad impressions | 1,000 | 1,000 |

The reported subtotal increases 50%, but the comparable product slice is unchanged. The other 400 after the transition cannot be called 400 newly generated impressions; its pre-transition level is unknown. Total campaign ads in this invented case are unchanged. Compare within a verified common scope or start a new all-network baseline.

A separate simplified count illustration: 100 ad displays with zero feed products, 600 with one, and 300 with two results in 1,000 ad displays and 1,200 product appearances. The product-occurrence count can exceed the ad count without a duplicate export. These are not unique viewers, clicks or units sold and the illustration does not define Google's attribution rules for allocating costs/conversions.

For old Video/App/Demand Gen product cost or conversion observations, keep previously unavailable metrics null; if a new export later reports $50 cost and two conversions, that does not establish a $50 increase or two incremental orders. Report the observed scope and check actual conversion actions and dates. For fuller private reports, see [Google's product reporting guide](https://developers.google.com/google-ads/api/docs/shopping-ads/reporting).

## Where TubeText fits

The [TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) describes analysis of accessible competitor video creatives or supplied authorized video links: hooks, offers, CTA, script and shots. Use those observations to build a research shortlist and testable creative hypotheses. The public creative evidence is not the private Google Ads campaign export, Product Performance report, conversion attribution, cost, or per-network delivered asset mix. Attach the merchant's own authorized metrics separately and keep competitor results unknown. A match by product name or creative family is not a reliable product-to-impression join.

[Review current Actor pricing](https://apify.com/tubetext/video-ad-analyzer/pricing) before running. This is static arithmetic and reporting guidance, not a live Google Ads API query, ad test or proof of performance.

Sources checked December 30, 2026.
