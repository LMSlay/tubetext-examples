# Estimate Amazon MCF fulfillment cost from the actual order-size mix

A shortlist of similar products may have the same expected monthly unit sales but very different fulfillment expenses when customers buy different basket sizes. For sales outside the Amazon store, do not substitute the Amazon-store FBA fee or apply the best MCF multi-unit rate to every unit.

Amazon's US Multichannel Fulfillment (MCF) rate card for **October 15, 2026–January 14, 2027** specifies rates by package size, shipping weight, delivery speed and units in an order. It also lists a 3.5% fuel/logistics surcharge. Check the rate card covering the shipment date, including peak and subsequent rates.

## Twelve units, different actual orders

Assume a fictional identical small-standard item weighing no more than 4 oz, standard speed and ordinary domestic delivery, with no additional special charges or discounts. In the cited **dated** rate card, the base rates are $7.53 per unit for a one-unit order, $5.17 for two, $4.29 for three, and $3.83 for an order of four or more.

| Actual order distribution | Units | Calculated base fulfillment cost |
| --- | ---: | ---: |
| 12 orders of 1 | 12 | $90.36 |
| 6 orders of 2 | 12 | $62.04 |
| 4 orders of 3 | 12 | $51.48 |
| 3 orders of 4 | 12 | $45.96 |

For each real order, multiply each eligible unit's applicable rate by its quantity, then add the order costs. At the card's 3.5% surcharge, the first and last scenarios are approximately $93.52 and $47.57 respectively, before any account-specific rounding or other charges. These are estimates, not a saving that can be obtained by combining unrelated customer orders in a spreadsheet.

## Put the result into a sourcing comparison

- Keep actual order-size mix separate for each sales channel. Amazon-store FBA and off-Amazon MCF are different fee schedules even if inventory is shared.
- Use fees for the verified packaged-item dimensions, weight, delivery speed, destination and shipment date; mixed products may have different rates within the same basket.
- Add landed product cost, applicable storage/inbound/return expenses, payment and sales-channel costs, special surcharges, and earned discounts separately. Do not assume preferred rates or FBA credits without eligibility and actual fee records.
- If you lack the basket mix, show scenarios rather than a single precise margin.

[TubeText Amazon Product Search Scraper](https://apify.com/tubetext/amazon-product-search-scraper) can help shortlist public ASINs using observed price and product information; it cannot retrieve your private MCF order mix, verified warehouse measurements, fee transactions, or supplier landed costs. Twelve arithmetic checks passed on this fictional order data; no live fulfillment order or Actor run was performed.

Sources: [Amazon US MCF peak fulfillment rate card, October 15, 2026–January 14, 2027](https://supplychain.amazon.com/docs/rate-card?ld=RPUSSOA-JungleScout-44147926#page=2) and [MCF pricing overview](https://supplychain.amazon.com/mcf/pricing).
