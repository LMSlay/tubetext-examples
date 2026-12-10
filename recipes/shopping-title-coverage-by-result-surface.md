# Check missing shopping titles by result type

When a shopping export contains prices and stores but omits some product names, split the rows by device and placement before measuring coverage. A feed can look healthy overall while one placement is unusable for matching products.

In this fictional sample, a same-query page review confirms a title on every visible card:

| Placement and device | Rows with a title in the export | What to check |
| --- | ---: | --- |
| Desktop product results | 19 of 20 | Inspect the one missing row. |
| Mobile product results | 20 of 20 | Keep as a comparison. |
| Mobile sponsored carousel | 0 of 8 | Check whether this placement is supported and how its fields are returned. |

The total is 39 of 48, but that number hides the last row of the table. If the collector doesn't document sponsorship or placement, keep it as unknown; don't infer it from a missing title.

Record query, country, device, placement and collection time before comparing the visible card with the export. Keep separate states for no title shown, a title shown but not exported, and a type of result you can't verify. You can log the observation for diagnosis without assigning it to a product. A merchant and price alone aren't enough to join it to a price history. If you have an independently verified offer identifier, retain its source and scope: [Google Merchant Center IDs](https://support.google.com/merchants/answer/6324405) are stable within their feed context and each variant needs its own ID. A search-results export needn't expose that ID.

Use this as a static quality check when evaluating [Google Shopping exports from TubeText](https://apify.com/tubetext). It does not demonstrate live results, sponsored-card support, or a product defect.
