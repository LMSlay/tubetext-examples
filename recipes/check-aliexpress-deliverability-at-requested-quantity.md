# Check AliExpress deliverability at the requested quantity before importing a product

A product can appear in a country-specific search and still be unavailable for a particular delivery destination or order quantity. Do not enable it for customer orders based solely on its search result.

## 1. Build the candidate list

[TubeText AliExpress Search Scraper](https://apify.com/tubetext/aliexpress-search-scraper) provides keyword-based product discovery. Its [public output schema](https://apify.com/tubetext/aliexpress-search-scraper/output-schema) includes optional `productId`, `url`, `shipTo`, `shipFrom`, `freeShipping` and `deliveryEstimate`. Preserve the product ID, URL, destination country and observed time.

These are search observations: neither a free-shipping flag nor an estimated delivery date confirms that a specified variant and quantity can be ordered to a particular destination. The public schema does not document an address-level delivery verdict.

## 2. Check the actual fulfillment conditions

On the product detail page, select the intended destination, variant and quantity. Check the offered shipping methods; repeat for the quantities the store actually sells. Fiidom's [shipping troubleshooting guide](https://help.fiidom.com/troubleshooting/why-can-t-i-select-a-shipping-method/) documents cases where a supplier ships single units but not multiple units to a destination. Use only authorized access, and do not place an order merely to validate the shortlist.

Keep destination and quantity checks separate, with timestamps and an evidence reference. Do not copy customer addresses into a public export.

## 3. Use a three-state gate

This is a fictional example of your downstream verification table, not live Actor output:

| Product | Destination | Quantity | Detail-page shipping check | Import decision |
|---|---|---:|---|---|
| A | DE | 1 | Available | Candidate for further review |
| A | DE | 2 | Explicitly unavailable | Block for this quantity |
| A | FR | 2 | Not checked | Hold for this destination |
| B | DE | 2 | Timeout | Hold and retry later |

Keep the candidate record even when a particular offer is blocked. A later supplier change can be rechecked without discarding your catalog mapping. Do not turn a transient error or missing shipping data into confirmed unavailability; do not treat an available quote as a guarantee of final availability, compliance, stock, or landed cost.

If one listing serves multiple markets, require a separate verified record for each supported destination/variant/quantity combination. A region-specific price or currency is not proof of fulfillment.

**Scope:** this workflow describes a manual or independently authorized downstream check; the search Actor is not claimed to provide the detail-page test, automatic checkout or supplier verification. No live product or order was tested for this example.
