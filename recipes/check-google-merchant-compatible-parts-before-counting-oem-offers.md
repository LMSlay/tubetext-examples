# Check Google Merchant compatible-part identity before counting OEM offers

A competitor can sell a new third-party dishwasher rack that fits several OEM models. Four compatible model names in four titles do not necessarily represent four competing products, and the OEM's barcode is not the barcode of a newly manufactured replacement.

[Google's compatible and refurbished third-party product guidance](https://support.google.com/merchants/answer/7558050) distinguishes the actual product from the equipment it fits. For an ordinary non-cartridge third-party replacement, the feed should represent one distinct product once, list compatible models in the description, identify the third-party maker in the title, and use that maker's product identifiers (not the OEM's). If a third-party refurbisher restored an all-OEM product, the identifier treatment is different: use the OEM identifiers and the refurbished condition. Review the separate cartridge rules and applicable local requirements. Do not guess identifiers or parts provenance.

## Worked example: one market, hypothetical dishwasher racks

Here all amounts are illustrative landed prices in euros. Each row has already been matched to the required size and pack count. A manufacturer-supplied part number is assumed to be independently verified where shown.

| Offer | Actual product | Fitment | Condition | Total | Classification |
|---|---|---|---|---:|---|
| A | OEM R100 | D10 | New | 80 | New OEM |
| B | PartsCo P700 | D10, D11 | New | 42 | Third-party compatible |
| C | PartsCo P700 | D11, D12 | New | 44 | Same compatible product, another offer |
| D | PartsCo P701 | D10 | New | 48 | Distinct third-party compatible |
| E | OEM R100, rebuilt using only OEM parts and warranty verified | D10 | Refurbished | 55 | Refurbished OEM |
| F | Unknown maker, listing says only “fits D10” | D10 | Unknown | 35 | Need evidence; do not classify as OEM |

B and C contribute two offers for one product, not two manufacturing identities or two D10-compatible prices (C does not itself confirm D10 fitment). Across the table the verified new third-party catalog contains two distinct products, even though three offers are shown. For D10 only, the lowest verified new compatible offer is €42, not €35; the lowest verified new OEM price is €80. The €38 difference represents different merchandise, not evidence that the OEM cut its price. Refurbished E is a separate condition and cost.

## Review checklist

1. Record marketplace, seller, exact variant, condition, observation timestamp, landed price, and source link; preserve the original product title.
2. Verify actual maker, original manufacturer part number or GTIN if assigned, and compatible equipment independently. Never copy an OEM identifier into a third-party feed because the part fits that machine.
3. Deduplicate verified manufacturer-and-part identities, but retain each comparable seller offer. Expand fitments only for fitment lookup, not product counts. A fitment is not proof of interchangeability.
4. For refurbished items, check who restored them, whether all components are OEM, and warranty evidence; unknown or mixed parts require investigation rather than a guessed classification.
5. For your own authorized Merchant Center data, reconcile title, image, condition and identifiers with the merchant's actual product before changing a feed. See [condition values](https://support.google.com/merchants/answer/6324469). For printer cartridges, follow the separate rules linked above.

The [TubeText idealo output schema](https://apify.com/tubetext/idealo-price-scraper/output-schema) includes market, product ID, offer title, shop and total with shipping where present. These observations can form a candidate table; they do not establish manufacturer-assigned identifiers, fitment certification, authenticity, component origin or a competitor's submitted Merchant Center data. A truncated or partial result is not complete market coverage. Use only authorized data and obtain missing manufacturer evidence separately.

Static synthetic checks: six rows, five verified offers, two distinct new third-party products, one new OEM product, one refurbished OEM offer, one unclassified offer, D10 minimum compatible €42, D10 minimum new OEM €80. No live Actor, Merchant Center submission, or seller contact was used.
