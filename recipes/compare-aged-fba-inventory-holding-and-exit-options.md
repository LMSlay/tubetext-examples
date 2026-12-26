# Compare aged FBA inventory holding and exit options

A product can have a promising public sales rank while your own units sit unsold. The decision to hold, discount, remove or liquidate inventory requires your seller-specific costs and stock age, not just a public product page.

## 1. Separate public listing data from your inventory ledger

Keep the marketplace, ASIN, seller SKU and FNSKU where available, quantity, account-specific age buckets, storage size, date, and currency. Compare the same offer and variant when reviewing public prices. Distinguish units already sold, remaining eligible units, stranded inventory, and inbound inventory.

Amazon's [official FBA overview](https://sell.amazon.com/fulfillment-by-amazon) explains monthly storage charges based on occupied volume, aged inventory charges, and removal, disposal or liquidation charges. The calculator provides estimates rather than a guarantee of your final costs. Check current account eligibility, rates, age buckets and deadlines in your authorized Seller Central information.

## 2. Compare incremental recoverable cash over the same planning horizon

The following USD example is fictional. One lot of 100 sellable units has already cost $700. This purchase cost is sunk for the choice between the options below (but still belongs in cumulative profit accounting). Assume an immediate exit can recover $2 per unit **net** of any applicable exit fees and that the same rate is available at the end of the holding horizon. Assume the incremental holding cost is $120, including modeled future storage, aged inventory and other holding expenses, regardless of sell-through in this simplified example.

A normal sale is assumed to yield $12 per unit after all modeled new variable costs, such as marketplace, fulfillment, advertising, discounts and returns, but before the historical product purchase cost. Use actual data and include other applicable costs; the amount is not a gross consumer price.

| Scenario | Sell normally | Exit remaining units | Future holding cost | Future net cash | Cumulative contribution after original $700 purchase |
|---|---:|---:|---:|---:|---:|
| Exit now | 0 | 100 | $0 | $200 | −$500 |
| Hold; 30 sold | 30 | 70 | $120 | $380 | −$320 |
| Hold; 10 sold | 10 | 90 | $120 | $180 | −$520 |

Holding is better by $180 vs immediate exit if 30 sales occur under these assumptions; it is worse by $20 if only 10 sell. Both may still lose money overall. The illustrative crossover is 12 normal sales: each sale adds $10 compared with exit, and $120 of extra holding cost must be recovered. Twelve is a tie; thirteen is strictly better. If sales yield no incremental improvement above the exit rate, paying more to hold cannot improve this model.

The cash from holding arrives later and may be uncertain. Include payment timing, capital costs, the remaining exit price, actual variable holding charges, risk of stock becoming unsellable, and downside scenarios before making a real decision. Never use an assumed liquidation value if the account has no verified eligible option. Do not double-count the same cost in both historical purchase cost and future net proceeds; do not treat negative cumulative contribution as a reason to keep spending.

## 3. Use public market observations to inform, not replace, the ledger

A [December 2026 FBA discussion](https://www.reddit.com/r/FulfillmentByAmazon/comments/1ysnrjj/whats_one_thing_youre_doing_differently_on_amazon/) includes seller self-reports of slow-moving products and storage charges, alongside different business plans. It is not audited financial evidence and does not establish how often inventory losses occur.

[TubeText Amazon Product Search Scraper](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) documents public product identifiers, price, ratings and sales signals, and optional details. Subject to permitted data use, use matched observations as a reference when comparing competing offers. They are not your actual inventory-age records, realized sales, cost of goods, fees, private settlement, or net profit. If a number is missing or unsupported, distinguish unknown from zero. Preserve source date and marketplace; do not label an approximate public sales signal as your own forecast.

For actual decisions, start with your authorized inventory and settlement records, calculate several scenarios on the same remaining stock and horizon, and manually check eligibility and any one-off charges. This example is static: no Actor run, order, repricing, inventory disposal, or liquidation was performed. Check [current Actor pricing](https://apify.com/tubetext/amazon-product-search-scraper/pricing) before optional execution.
