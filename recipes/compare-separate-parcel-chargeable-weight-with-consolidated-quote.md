# Compare separate parcel chargeable weight with a consolidated quote

A sourcing shortlist can show low seller prices even when international delivery is expensive. Before ordering legal goods from multiple suppliers, compare separate parcels and consolidation using the actual packed dimensions and gross weights of each shipment option.

## Separate merchandise fields from shipping fields

A product listing or a seller's net item weight is not a final package measurement. For each supplier record the product ID, exact SKU or specification, quantity, quoted item price, currency, and date. Then record separately the packed parcel ID, external dimensions, gross weight, destination, carrier service, dimensional divisor, rounding rule, minimum charge and any handling fees.

For example, [DHL Express UK's published weight guide](https://www.dhl.com/discover/en-gb/ship-with-dhl/products-and-services/weight-and-dimensions) describes computing the volumetric weight with external dimensions in centimeters divided by 5,000, comparing volumetric and actual weight for each piece, then adding the pieces. Actual carrier, service, origin, destination, surcharge and rounding terms must be confirmed. Other services may use different rules.

## Worked example: the maximum is calculated per piece

These numbers are fictional, before any carrier rounding.

| Parcel | Gross kg | Outside dimensions cm | Volumetric kg | Chargeable kg |
| --- | ---: | --- | ---: | ---: |
| A: bulky, light item | 1.0 | 40 × 30 × 20 | 4.8 | 4.8 |
| B: compact, heavy item | 5.0 | 10 × 10 × 10 | 0.2 | 5.0 |
| Separate total | 6.0 | Not one package | 5.0 | 9.8 |

Taking the maximum of the totals (6 kg versus 5 kg) would incorrectly produce 6 kg under the described per-piece rule. The correct unrounded comparison is 9.8 kg.

Suppose a warehouse can safely pack both items together and confirms a new gross weight of 6.3 kg with outer dimensions of 40 × 30 × 25 cm. This produces 6.0 kg volumetric weight, so chargeable weight is 6.3 kg before rounding. The reduction is 3.5 chargeable kilograms, not 3.5 kilograms of physical goods.

## Translate the difference into a decision, not an assumed saving

Suppose the two shipping quotes actually use a hypothetical linear $8 per chargeable kg rate, identical other charges and no rounding. Separate freight is $78.40 and combined freight is $50.40, a $28 difference. With $12 in added consolidation/receiving/repacking costs, the combined total is $62.40 and the modeled saving is $16. With $35 in added fees, combined total is $85.40, which is $7 more expensive. Real rates may have steps, minimums, taxes, fuel or remote-area surcharges, or different delivery and insurance terms; use written actual quotes rather than the hypothetical linear formula.

Set a warehouse arrival cutoff, confirm handling suitability and preserve adequate protective packaging. Compare domestic transport, additional warehouse charges, customs and legally applicable taxes separately. Do not assume every product can share a parcel or remove packaging required for safety, identification, compliance or return acceptance. If actual measurements or quote terms are missing, leave the international cost unknown rather than assign zero or assume the item fits.

## Where TubeText fits

The [TubeText Taobao & Tmall Scraper](https://apify.com/tubetext/taobao-tmall-scraper/output-schema) documents public product title, price, promotional price, seller and shipping-origin city, plus optional seller information. It can help build a dated lawful sourcing shortlist. It does not measure final carton dimensions, confirm actual gross weight, quote a warehouse service, validate customs classification or determine final landed cost.

Keep independent carrier and warehouse quotes with each product comparison. Use authorized supplier data and applicable source permissions. Refer to the [current Actor pricing](https://apify.com/tubetext/taobao-tmall-scraper/pricing) rather than assuming data collection is free. All parcels, measurements and rates in this static example are invented; no shipment, order, Actor or carrier quote was executed.
