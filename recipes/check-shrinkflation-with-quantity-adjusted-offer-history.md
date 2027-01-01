# Check shrinkflation with quantity-adjusted offer history

A product remains $12 month after month. Has it become more expensive? Check how much of the product each offer actually contains before ranking its price history. This example is for authorized retail monitoring and product research, not an estimate of national inflation.

## Separate two price series

Keep the price for the purchased package and the price per common physical quantity as separate measures. A stable package price can coexist with a higher quantity-adjusted price. [BLS's explanation of product size changes](https://www.bls.gov/opub/btn/volume-12/measuring-shrinkflation-and-its-impact-on-inflation.htm) describes this distinction in consumer price measurement. It also distinguishes larger promotional packs from temporary discounted prices and multi-buy offers.

## Example: identical formulation, different pack sizes

Assume the same brand, formulation and market, currency USD, net declared quantity in grams, comparable seller terms, no missing stock or conditional coupon. These are invented observations, not live product prices.

| Observation | Package price | Net contents | Price per 100 g | Change vs January per 100 g |
|---|---:|---:|---:|---:|
| January baseline | $12.00 | 600 g | $2.00 | 0% |
| February smaller pack | $12.00 | 500 g | $2.40 | +20% |
| March price cut | $11.40 | 500 g | $2.28 | +14% |
| April temporary bonus pack | $12.00 | 750 g | $1.60 | -20% |
| May standard package returns | $12.00 | 500 g | $2.40 | +20% |
| June unknown variant size | $12.00 | Unknown | Unknown | Not comparable |

A February quantity reduction of 16.67% leads to a unit-price rise of 20%, not 16.67%. The March nominal price fell 5% relative to January, but the price per 100 g remains 14% above it. April is temporary upsizing, not evidence that the ordinary 500 g SKU dropped in price. May returning to $2.40 is a reversal of the temporary offer, not a new change in the standard pack.

For each comparable row calculate:

    effective_price_per_100g = package_price / net_quantity_g * 100
    quantity_adjusted_change = effective_price_per_100g / baseline_effective_price_per_100g - 1

A product family may include both packs simultaneously. If a promotion has eligibility requirements, preserve its conditions and do not treat it as the standard offer. For shipping, tax and checkout costs, use another explicitly labeled basis and don't mix those values with the listed price.

## Review checklist

1. Store the observation time, market, currency and source independently of the product's description.
2. Keep exact variant, seller and product identifier; a family title is not a variant match.
3. Record declared net weight, volume or count; do not substitute shipping weight or packaging dimensions.
4. Verify multipack quantity and content per item, avoiding multiplication twice.
5. Convert to the same physical unit before calculating a comparison.
6. Preserve raw price and normalized price independently; never overwrite raw observations.
7. Use an equivalent formulation and quality, not a visually similar replacement.
8. Mark new identifiers separately; link a size-change successor only after independent product evidence.
9. Preserve temporary bonus packs as distinct offers, with their known time window.
10. Record conditional coupons, membership and minimum-order restrictions separately.
11. Mark unavailable observations and unknown pack sizes as gaps; neither is a zero-dollar price.
12. If data source or coverage changes, keep overlapping observations and separate the series until comparability is established.
13. Compare changes within the same cohort and checkpoint; don't treat a newly found cheaper SKU as a prior product's price cut.
14. Keep listed quotes apart from purchases. A quantity-adjusted observed quote is not realized revenue, sales volume or a consumer price index.

## Where TubeText fits

The [TubeText Amazon Product Search Scraper](https://apify.com/tubetext/amazon-product-search-scraper) accepts product links/ASINs and keyword searches, provides listed prices, and has an optional product-detail stage with specifications when available. Net quantity needs to be verified separately when the listing is ambiguous or incomplete. It is not a transaction panel, a verified pack-size-change registry, or a guarantee of past coverage. Keep your dated observations locally and consult the Actor's current pricing and schema before any run. No data extraction or billed Actor was run for this static example.

For a broader comparison, [USDA's Food-at-Home Monthly Area Prices documentation](https://ers.usda.gov/data-products/food-at-home-monthly-area-prices/documentation) separates price index and unit value and explains the use of weighted retail data; a small collection of public quotes cannot substitute for such a dataset.
