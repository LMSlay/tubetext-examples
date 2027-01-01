# Check Google Merchant pause and archive before comparing assortment coverage

A retailer can keep an offer available on its own site while temporarily withdrawing it from advertising. When measuring how much of a catalog appears in search, keep a fixed cohort and a separate record of changes in visibility settings. Otherwise a smaller reporting list can look like improved coverage even if no new offer has appeared.

## Distinguish a short pause from a longer exclusion

Google's [pause attribute documentation](https://support.google.com/merchants/answer/11909930?hl=en) describes a short interruption (up to 14 days) for ads with `pause=ads`, or ads and free listings with `pause=all`. An all-surface pause beyond this period can cause automatic archiving. Reactivation after a prolonged pause may take additional time. A longer interruption or an exclusion limited to free listings should instead be managed via the appropriate [destination settings](https://support.google.com/merchants/answer/6324486). Actual unavailability belongs in [availability](https://support.google.com/merchants/answer/6324448?hl=en), not an artificial stock status used to control marketing.

The [product-management documentation](https://support.google.com/merchants/answer/14996874?hl=en) explains that archived items are removed from the main product list and several console views. This is a change in reporting scope, not proof that their historical sales or activity were erased. Check the archive and processed item status before comparing two exports. Removing a pause is an action on the merchant's data, not a guaranteed impression or immediate recrawl.

## Fictional audit: hold the original cohort constant

Assume 100 distinct, exact variants in one market and one destination were selected for a visibility audit. The numbers are invented and are not observations of Google or a retailer.

| Observation | Baseline | Subsequent check |
| --- | ---: | ---: |
| Original tracked variants | 100 | 100 |
| Variants actually observed in the sampled destination | 70 | 70 |
| Original variants retained in the merchant's current main-list export | 100 | 80 |
| Original variants in archive, not observed | 0 | 20 |
| Other original variants not observed | 30 | 10 |

A naive calculation rises from 70/100 = 70% to 70/80 = 87.5%, an apparent 17.5 percentage-point improvement. The fixed-cohort observation rate is still 70/100 = 70%. There are no additional observed variants. This example assumes that all 70 observed variants are still in the main-list export. It is an analyst's hypothetical calculation, not a Merchant Center metric. Actual impression coverage would require a defined impression dataset.

At the item level, identify a five-day ad-only pause, a ten-day all-surface pause, an all-surface pause continuing beyond 14 days, a destination-specific long exclusion, and a genuine stock outage as separate cases. The first can leave free listings eligible; the second suppresses both within the stated pause scope; the third needs an archive check; the fourth needs destination-level status; the last needs actual availability evidence. Eligibility is not visibility, and the public observation cannot establish which setting a competitor used.

## Audit checklist

1. Freeze the baseline exact product/variant IDs.
2. Record the same market, query, destination and observation definition.
3. Separate newly added, removed and archived IDs from that baseline.
4. Record owner-only `pause` value and date when available.
5. Treat `ads` and `all` as different scopes.
6. Track the 14-day boundary without assuming instant status changes.
7. Check archived IDs separately instead of treating them as deleted.
8. Use destination-specific exclusions for the appropriate surface.
9. Record genuine availability independently from marketing settings.
10. Preserve historical exports rather than assuming a current view contains the old cohort.
11. Compare sampled observed counts and the fixed denominator separately.
12. After removing a pause, verify processed status and separately observe serving.
13. Label an absent competitor row as not observed; do not infer its private feed settings.
14. Record price and shipping only for exact matched public offers, at the observed time.

For a distinct source of public offer observations, [TubeText Idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper/api) lists shop prices and shipping-inclusive totals in six supported markets (DE, AT, FR, IT, ES and UK). It cannot inspect a merchant's Google account, diagnose a competitor's pause setting, establish Google impression coverage or prove checkout stock. Use the authorized merchant's own records for those fields. Keep source-specific observations separate rather than merging absence on one platform with another platform's stock status.

Static educational example only. No merchant feed was accessed or changed, no live search coverage was measured, and no Actor was executed.
