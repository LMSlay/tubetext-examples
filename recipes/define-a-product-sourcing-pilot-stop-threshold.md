# Define a product-sourcing pilot stop threshold before ordering inventory

A promising Amazon listing is not proof that a new store can sell the product profitably. Use public product research to identify comparable offers and specific product gaps, then decide what evidence would justify a limited pilot.

## Keep the evidence separate

| Evidence | Record | What it cannot establish |
| --- | --- | --- |
| Comparable product | ASIN, marketplace, observed price, currency, date, exact variant | Your achievable checkout price |
| Customer complaint | Relevant review excerpt or theme, product variant, observation date, sample size | Defect frequency across all buyers |
| Supplier quote | Supplier legal identity, SKU, quantity, unit price, expiry, shipping terms | Delivered batch quality |
| Landed cost | Freight, duties, packaging and receiving assumptions or confirmed costs | Future cost if terms change |
| Pilot | Actual advertising spend, completed orders, refunds, fulfillment and other costs | Future performance at larger scale |

Treat missing information as unknown. Keep quote dates and measurement periods; do not silently carry an expired quote into an updated recommendation.

## Calculate an explicit stop threshold

Use one consistent currency and one order denominator. In this fictional example, one new order contains one unit. Revenue is after discounts; the return reserve is an expected incremental loss per order, net of recoverable value, not a second deduction of the original product cost.

| Input | Scenario A |
| --- | ---: |
| Net selling price | $30 |
| Product + allocated inbound freight and duties | $11 |
| Outbound fulfillment | $4 |
| Payment and marketplace fees | $2 |
| Incremental return reserve | $2 |
| Pre-acquisition contribution | $11 |
| Required contribution after acquisition | $3 |
| Maximum acquisition cost per new order | $8 |

Break-even acquisition cost is $11, but the $3 minimum contribution makes $8 the actual pilot stop threshold. This is contribution, not company-wide net profit: fixed overhead, applicable taxes and other omitted costs must still be accounted for.

If a replacement supplier quote increases the landed cost by $3, the pre-acquisition contribution becomes $8 and the allowable acquisition cost becomes $5. If a verified competitive change forces a $2 price reduction as well, it becomes $3. An identical $7 acquisition cost passes the original contribution rule and fails both revised scenarios. The alert should show which input changed and why the decision changed, rather than treating every percentage change as equally important.

A pilot with $70 attributed acquisition spend and ten comparable new orders has a $7 acquisition cost. If order-level attribution is missing or there are zero orders, do not substitute zero for that cost. Record the missing denominator or actual spend without a conversion; keep the pilot budget cap and evidence requirements separate. If returns are not mature, use a clearly labeled reserve and reconcile it later against actual returns. Do not include unverified repeat-order revenue to justify spending more.

## Where TubeText fits

[TubeText Amazon Product Search Scraper](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) documents public offer fields such as ASIN, displayed price, currency, ratings and a displayed monthly purchase signal. Optional detail collection documents a small sample of top reviews and product details. A displayed “X+” purchase signal is not exact sales volume. The sample is not a representative survey or a return-rate measurement.

Use those results as dated comparison evidence under the applicable site permissions. Obtain genuine supplier quotes, samples, applicable import requirements, actual checkout costs and pilot results separately. The Actor does not calculate verified landed costs, forecast customer acquisition cost, observe private conversion data or guarantee profit. See [current pricing](https://apify.com/tubetext/amazon-product-search-scraper/pricing); collection and optional details can incur fees.

For authorized Amazon sellers, [Product Opportunity Explorer](https://sell.amazon.com/tools/product-opportunity-explorer/) includes platform-side purchase and return trends that public listing observations do not establish.

Static worked example only. All monetary inputs and pilot results here are invented; no Actor, order or advertisement was run.
