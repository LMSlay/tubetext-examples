# Paris hotel tourist tax: all guests and chargeable guests are not always the same

A hotel price search often starts with the total number of occupants. When you reconcile a city tax with a booking quote, also check which guests owe it, whether the calculation depends on the lodging classification, and when the tax applies.

This example uses Paris's official [2026 tourist-tax schedule](https://taxedesejour.paris.fr/includes/download/rv3R1V-Les-tarifs-en-vigueur-a-partir-du-1er-janvier-2026.pdf) and [municipal information and simulator](https://taxedesejour.paris.fr/). The schedule distinguishes classified lodgings from unclassified accommodation. Eligible minors are exempt; they are nevertheless included in the guest count used to allocate the nightly accommodation cost in the unclassified lodging calculation. The rate and exemptions depend on the stay, not just the date you made the reservation. Verify the current schedule for future dates and the actual legal classification with the provider. A customer review rating is not the official accommodation classification.

## Two fictional 2026 quotes

Assume two taxable visiting adults and two children under 18 stay three nights in one room. Neither adult is otherwise exempt. Both fictional room rates are EUR 160 per night before tourist tax; no other differences or charges are assumed.

| Case | Tax calculation | Tourist tax for this group |
| --- | --- | ---: |
| Officially classified four-star hotel | EUR 8.45 per taxable adult per night | EUR 50.70 |
| Unclassified lodging | EUR 160 / 4 actual occupants = EUR 40 per person per night; 5% base tax and additional levies give EUR 6.50 per taxable adult per night in this example | EUR 39.00 |

The official schedule limits the inclusive unclassified rate to EUR 15.93 per taxable person per night in 2026. The example is below that cap; the chosen inputs avoid fractional-cent rounding. Use the municipal calculator for other prices, caps, exemptions, or stays spanning rate changes. Dividing by taxable adults alone in the unclassified example would incorrectly yield EUR 78 for the family. Adding all four occupants to the classified tax multiplier would incorrectly yield EUR 101.40.

The estimated whole-stay totals, if the tax is not already included, are EUR 530.70 and EUR 519.00. These are illustrative calculations for stated fictional selectors, not actual bookable offers or tax amounts for a real family.

## Check the final seller breakdown

- Preserve actual occupancy and the count of chargeable guests separately. Do not infer an exemption from country or review language.
- Use the property location, verified lodging class and stay dates, not a generic star score.
- [Google's hotel price structured-data reference](https://developers.google.com/hotels/hotel-prices/structured-data/hotel-price-structured-data) requires the whole mandatory price even when some charges are collected onsite; individual charge components may be absent. The payment point and inclusion in the total are independent.
- If EUR 530.70 already includes a EUR 50.70 city-tax amount, do not add another EUR 50.70. If only EUR 480.00 is shown and the provider confirms the tax is excluded, add it once. If inclusion or guest eligibility is uncertain, label the reconciliation unverified.

The [TubeText Google Hotels public output schema](https://apify.com/tubetext/google-hotels-scraper/output-schema) documents price observations including displayed stay total and a taxes-and-fees inclusion flag. That flag is not a per-person city-tax formula, official lodging classification check, or proof of the final payable breakdown. Start with [matching guest ages](google-hotels-child-ages-vs-guest-count.md) and [fee units](google-hotels-fee-per-stay-vs-per-night.md); confirm the actual offer with the seller before booking. [Current Actor pricing](https://apify.com/tubetext/google-hotels-scraper/pricing) applies to any new data collection.

TubeText Labs maintains the Actor. No hotel search, booking, payment or Actor run was made for this guide.
