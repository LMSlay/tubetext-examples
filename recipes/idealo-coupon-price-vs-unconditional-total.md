# Compare idealo prices without assuming a voucher applies

A result marked “Gutschein-Code erforderlich” needs a voucher code. It can be a useful lead, but it isn't the same offer as the lowest unconditional delivered price. Keep the two rankings separate.

## Preserve the offer's conditions

- Match the same product variant, seller destination, quantity and currency. Keep the observed item price, shipment charge, delivered total, timestamp and seller URL.
- Record whether the displayed offer is conditional, unconditional, or unknown. When there is a code, record the seller's stated scope and whether the displayed number already includes it. Check expiry, minimum qualifying spend, new-customer or subscription requirements, and whether the coupon applies to the item or shipping. Do not subtract a code twice.
- Use only known unconditional offers for the public baseline. Compare eligible conditional prices in a separate scenario, using the same delivery destination and basket. If a condition is not verified, mark it unknown rather than treating it as an available saving.

## Static comparison: same variant and destination

| Offer | Evidence | Delivered comparison |
|---|---|---|
| A | €100 item + €5 shipping; no code required | €105 unconditional |
| B | €110 item + €5 shipping; €15 code for new customers | €115 ordinary or €100 for verified eligible customers |
| C | €99 advertised; code and shipping not verified | Unknown. Do not move it to first place |

A returning customer pays less with A than B. An eligible new customer may pay less with B. Checkout can still change the observed terms; keep the observation time rather than presenting either price as guaranteed.

[idealo's Deals page](https://www.idealo.de/preisvergleich/deals) shows code-required labels, and [its shopping guidance](https://www.idealo.de/magazin/e-commerce/black-friday-tipps) describes common minimum-spend and new-customer conditions. [TubeText idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper/output-schema) documents offer prices and totals including shipping; use those as observations, not a coupon-eligibility verdict. No live price, Actor run or checkout was tested for this invented fixture.
