# A missing GTIN in a Shopping export is not proof that none exists

If a competitor's public page or your export doesn't show a barcode, mark it as **not observed**. An empty field can mean the source omitted the GTIN or that it belongs to a different selected variant. It does not tell you that the manufacturer never assigned one.

For a feed you manage, [Google's identifier guide](https://support.google.com/merchants/answer/6324478) reserves `identifier_exists=no` for cases where you know the relevant identifiers do not exist. [Google's missing GTIN troubleshooting guide](https://support.google.com/merchants/answer/14899834) explains how GTIN, brand and manufacturer part number (MPN) apply. Check the applicable category and target country. Keep evidence tied to the exact size, color and packaging combination.

| Synthetic evidence | Next step |
|---|---|
| Manufacturer assigned a GTIN, but current export is blank | Recover the exact identifier from the manufacturer or variant packaging. |
| A GTIN appears in the export | Verify it belongs to this variant and pack size before using it. |
| Brand and manufacturer part number are verified, but no GTIN was assigned | Keep the verified values and check the category's rules. |
| Maker confirms that a custom one-off has no assigned identifiers | Record that confirmation; assess the documented `identifier_exists=no` path. |
| Only a blank field on a public page | Keep identifier status unknown. Don't copy a sibling's barcode or invent one. |

For public offer research, [TubeText's idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper/output-schema) documents captured offer fields. Save the source URL, observed variant and timestamp; treat identifiers not present in the source as unknown. A public snapshot does not prove what a merchant submitted in its private feed.

The five examples were checked as synthetic decision cases. No Merchant Center account, feed submission, barcode lookup or Actor run was used.
