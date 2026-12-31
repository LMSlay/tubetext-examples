# Distinguish Google Merchant pickup later from items physically in stock

A shopper who needs an item today may see a lower online offer with store pickup tomorrow. That is not evidence the item was on the shelf today. Keep fulfillment timing and inventory evidence as separate columns instead of converting every pickup annotation into stock.

## Official rules (checked December 31, 2026)

Google's [local inventory ad pickup reference](https://support.google.com/merchants/answer/16970567) describes store/product/policy precedence. A store-specific record overrides product-level data; a product-level pickup SLA overrides the policy default. Here SLA means the promised pickup timing. Same-day pickup requires an explicit store inventory row indicating stock and an effective same-day SLA; the policy UI cannot set same-day. Next-day pickup may be available whether or not that particular store has stock. Later options may involve shipment to the store. Google can also create eligible later-pickup inventory using online availability and a valid later SLA for linked stores without an existing local record. This generated pickup offer is not evidence of physical stock.

The reference concerns local inventory ads. Use the [pickup later requirements](https://support.google.com/merchants/answer/14633302?hl=en) to check program, country and website eligibility; the website must let shoppers choose the location and order for a later collection. A closed store can move the displayed pickup day. [Google's local pickup policy](https://support.google.com/merchants/answer/15877748?hl=en) also describes pickup fees and thresholds. Actual checkout cost and readiness can differ from a listing. No ad serving or store inventory is guaranteed by the following checks.

## A fictional single-product comparison

Assume the product is identical everywhere; the table represents merchant-owned records (not data retrieved from competitors). Store locations are linked, the website is eligible and supports the promised pickup; no cutoff, opening-hour or order constraint applies unless noted. Use descriptive normalized SLA labels in your own table; consult current accepted feed values for the actual import.

| Store | Online availability | Local inventory row | Local SLA | Product SLA | Policy default | Indicated pickup class |
|---|---|---|---|---|---|---|
| A | In stock | In stock | Same day | Next day | 3 days | Today; local row wins |
| B | In stock | Out of stock | Next day | Same day | 3 days | Tomorrow, not shelf stock |
| C | In stock | Out of stock | Same day | Next day | 3 days | Not eligible for same-day |
| D | In stock | None | None | 3 days | Next day | Later may be generated, physical inventory unknown |
| E | In stock | None | None | Same day | Next day | No automatic today offer |
| F | Out of stock | None | None | 3 days | Next day | No automatic later offer under this rule |
| G | In stock | In stock | None | Next day | 3 days | Tomorrow; product default wins |

The local availability field and the pickup class answer different questions. A missing local entry must remain missing in a physical-inventory audit, even when Google treats it as unavailable for a local pickup rule.

If two matched offers are advertised at EUR 100 (A, EUR 5 mandatory pickup charge) and EUR 95 (B, no pickup charge), the modeled pickup totals are EUR 105 versus EUR 95. B is 10 cheaper if tomorrow works; if the buyer needs the product today, A is the only eligible one of these two in this simplified example. Do not promote A as an available same-day purchase without verifying the actual store cutoff and checkout, or report B as sold out everywhere simply because there is no local stock. If B's EUR 95 price already includes the pickup charge, do not add it again. If the fee is unknown, don't set it to zero.

## Where public prices fit

[TubeText Idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper) documents shop offers, listed price, shipping-inclusive total, delivery text and ratings across DE, AT, FR, IT, ES and UK. It is useful for a public same-product price baseline. Its delivery text is not a verified store pickup SLA; shipping-inclusive total is not necessarily a pickup checkout total; no private Merchant Center feed, linked-store identity, POS quantity, transfer inventory or reservation is supplied by this tool. Its six markets are not evidence of pickup annotation availability in those countries. Check current Actor event and Start pricing before a run.

To audit your own merchant offers, keep the public quote and observed delivery text separately from authorized store data, the source and timestamp of the available-to-promise statement, local stock state (including unknown), the store override, product/default SLA, fee inclusion, and actual checkout timing. Match product identifiers, variant, package quantity, currency and market first. Do not infer competitor store stock from public delivery estimates.

## Static validation cases

1. A resolves to today despite its slower product default.
2. B resolves to tomorrow despite its out-of-stock local row.
3. C is not eligible for the same-day annotation.
4. D uses 3 days over the policy's next day; automatic creation can be eligible but does not establish physical inventory.
5. E does not become eligible for today through the missing local row.
6. F lacks the required online stock for automatic later creation.
7. G resolves to tomorrow when the local override is absent.
8. Changing G's product SLA to absent delegates to the policy, not a local same-day promise.
9. An unlinked store cannot qualify for automatic generation just from the product-level SLA.
10. An unknown physical-stock row stays unknown after an eligible later pickup offer.
11. EUR 100 plus EUR 5 pickup fee is EUR 105; EUR 95 plus zero is EUR 95.
12. In the same-deadline example, today's candidate A is the only timely eligible choice; relaxing to next day makes B cheaper by EUR 10.
13. An included fee is not added twice, and an unknown fee cannot be ranked as zero.
14. Closed-store days or a missed cutoff require real checkout confirmation; no guarantee of actual readiness.
15. Shipping estimate, local pickup readiness and physical stock remain distinct, including across markets.

These are static illustrations for data-quality and cost comparisons. No Actor, ad campaign, feed modification or purchase was executed.
