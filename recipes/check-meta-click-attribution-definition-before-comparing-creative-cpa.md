# Check Meta's click attribution definition before comparing creative CPA

A change in reported click-through cost per purchase can come from a measurement change, not just creative performance.

In its [March 3, 2026 measurement announcement](https://fa-ir.facebook.com/business/news/click-attribution), Meta described a phased change for campaigns optimized for website or in-store conversions: click-through attribution would be limited to link clicks, while conversions associated with other forms of interaction would move to the renamed engage-through category. Meta also announced a five-second rather than ten-second video engagement threshold. The company stated the change would not alter billing. Check which reporting definition applies to each export; the announcement does not establish the rollout date for any individual account.

## Synthetic example: the same spend, events, creative and reporting window

These fictional conversion events are assumed to be mutually exclusive and otherwise eligible under both example definitions. Video durations exceed ten seconds, timing is simplified and no event has multiple eligible interactions. This is an illustration, not a recreation of Meta's actual attribution algorithm.

| Event type | Count | Illustrative old report | Illustrative updated report |
|---|---:|---|---|
| Purchase after a link click | 20 | Click-through | Click-through |
| Purchase after a share/save, no link click | 10 | Click-through | Engage-through |
| Purchase after 10+ seconds of video attention, no click | 8 | Engaged-view | Engage-through |
| Purchase after 5–9 seconds, no click | 5 | Outside this old engaged-view example | Engage-through |

For $600 spend, the illustrative old click CPA is $600 / 30 = $20. The updated click CPA is $600 / 20 = $30, an apparent 50% increase, although the same 20 link-click purchases and same spending remain. The observed spend does not rise from $600: the category definition changed.

Under these disjoint assumptions the old engaged-view bucket has eight purchases and the new engage-through bucket has 23. This does not prove there were 15 additional orders, or that a shorter hook improved conversion. Five of the previously uncategorized events meet the shorter illustrative video threshold; ten have moved from another category. Real attribution can involve overlapping touchpoints, windows, modeled results and reporting changes. Do not add exported categories unless their denominators and deduplication semantics support that calculation.

## Before comparing creatives across a reporting transition

- Retain the exact creative revision, placement, optimization objective, currency, campaign scope, conversion action, reporting period and attribution settings from each export.
- Mark the attribution definition and available columns; keep unknown transition dates unknown. If a matched definition cannot be obtained for the comparison, flag the CPA as non-comparable.
- Distinguish link-click events from purchase conversions attributed to link clicks. Keep platform result counts separate from deduplicated order-system outcomes. Never reconstruct the new column by subtracting shares, saves, or likes from the old number of purchases.
- Check the [Meta reporting guidance](https://developers.facebook.com/documentation/ads-commerce/marketing-api/insights) for metrics, breakdowns and attribution settings available to your authorized account. Preserve both spend and conversion counts; do not average individual ad CPAs when aggregating. A randomized lift test or another appropriate causal design is required to estimate incremental impact.

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) documents hook, angle, offer, CTA, transcript, shot list and public creative evidence. Use those attributes to code the creative before joining your own authorized reporting export. A public competitor ad does not expose its attributable conversions, rollout version or incremental sales. The guide contains only static illustrative arithmetic; no live ad account, campaign change or Actor run was used.
