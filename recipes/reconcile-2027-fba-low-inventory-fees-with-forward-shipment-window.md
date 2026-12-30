# Reconcile 2027 US FBA low-inventory fees with the forward shipment window

A public product page showing a high sales badge or a low-stock message is not a seller's fulfillment inventory ledger. Starting February 1, 2027, Amazon's announced US FBA low-inventory fee calculation changes; a single trailing estimate no longer determines the outcome.

## 1. Select the rule by assessment date and marketplace

According to Amazon's published US fee documentation, until January 31, 2027 the low-inventory metric uses average daily inventory divided by average daily shipped units across trailing 30- and 90-day periods. Eligible products can incur the fee when both results are below 28 days.

From February 1, 2027 the announced method uses sellable FBA inventory at the weekly assessment, compared against actual average daily shipments in the preceding and following 28-day windows. Both coverage values must be below 28 days. The larger value determines the applicable band. Amazon says the charge is delayed until the forward window is known and is tied to the units shipped in the first seven days after assessment, not the whole 28-day forward window. It will appear separately in the payment report. Confirm effective dates, details, current bands and exemptions in your authorized account.

Sources: [2027 US fee changes announcement](https://sellercentral.amazon.com/help/hub/reference/external/G201411300?itemid=23011&locale=en-us), [prior low-inventory fee](https://sellercentral.amazon.com/help/hub/reference/external/GV43F6S76Y9DHYRH?language=en_US), [2027 US low-inventory fee](https://sellercentral.amazon.com/gp/help/external/GFU8NTVGHP2JQLCR?locale=en-us). Seller Central may require authentication to read the complete help and account reports; dates and examples were checked against its publicly indexed official documentation on December 30, 2026.

## 2. Use public sourcing data as a separate input

[TubeText Amazon Product Search](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) provides public ASIN, price, rating, review and sales-signal fields, with optional product details. These observations can help shortlist candidates and check listing identity. They do not expose the seller's FNSKU-level inventory, average daily shipped units, low-inventory fee exemptions or the actual fee charged. The public bought-in-past-month indicator is not an exact seller shipment denominator.

Keep marketplace, ASIN, seller SKU and FNSKU mapping, assessment date, source report date, sellable FBA units and shipment windows from the seller's own authorized data. Do not add merchant-fulfilled stock to FBA sellable inventory or infer an exemption from listing rank.

## 3. Fictional assessment examples

Suppose the weekly stock count is 240 sellable FBA units and the seller has no exemption; the table varies the actual average number of units shipped per day. All rates and order counts below are illustrative, not a fee quote.

| Scenario | Trailing daily shipments | Following daily shipments | Trailing coverage | Following coverage | Condition |
|---|---:|---:|---:|---:|---|
| Demand remains high | 12 | 10 | 20 | 24 | Both below 28 |
| Demand eases | 12 | 6 | 20 | 40 | Not both below 28 |
| Demand jumps | 6 | 12 | 40 | 20 | Not both below 28 |
| Forward window not complete | 12 | Unknown | 20 | Unknown | Pending |

For the first row, 240/12 = 20 and 240/10 = 24; the higher coverage is 24. If the applicable example rate is $0.36 per eligible unit and 50 units ship on days 1–7, the illustrative charge is $18, not $100.80 for all 280 units in four weeks (10 per day × 28 days). Actual forward averages, eligible shipped units and rate must come from the relevant report. The $0.36 is an example assumption, not an all-product or universal price. No charge is indicated by the two-period condition in the second and third cases.

Exactly 28 days in either window does not meet a strict below-28 threshold. Amazon also describes a no-sales exception for an empty trailing or following shipment period. Do not treat missing records as zero sales or calculate division by zero. If the forward window is incomplete, keep the provisional result pending even if trailing coverage is short.

## 4. Reconcile accrual and cash

Use a row for each market, FNSKU and weekly assessment. Preserve both shipment-period endpoints and the actual first-week shipment count. Store the estimated rate, exemptions, reporting status and separately posted fee. Later eligible reimbursements should be recorded separately and linked to the original charge, not marked as paid until verified.

Inventory forecasts and the recommended minimum inventory level can inform future replenishment but do not replace the two actual shipment windows. A signup or launch incentive is not recurring unit margin. Public product observations can support competitive checks while the seller's authorized transaction and inventory reports determine actual exposure.

This is a static sourcing and accounting example. It does not run an Actor, access Seller Central, calculate a specific account's fees, recommend a purchase quantity or promise lower fees. Recheck Amazon's US workflow when the new rule takes effect.
