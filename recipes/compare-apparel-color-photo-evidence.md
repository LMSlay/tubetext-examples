# Compare apparel color evidence across storefronts

A dress can look cream in one buyer photo and white in another. Before deciding which offer to source, separate the seller's variant claim, the appearance of a photograph, and the actual garment. This is a fictional, text-only worksheet for buyers and sourcing teams, not a live marketplace run or image-matching demonstration.

## Record one row per offer and desired variant

Use authorized exports, seller specifications or images you have permission to inspect. Keep original materials unchanged. Record the capture date, destination, seller, actual listing identifier, selected size/color, currency, price conditions, and source of each observation. Separate listing price, selected-variant quote, delivery charges and final landed cost. Do not compare a headline discount with an unverified variant quote.

| Field | Offer A | Offer B |
| --- | --- | --- |
| Listing identity | Fictional A-101 | Fictional B-202 |
| Destination and currency | Singapore / SGD | Singapore / SGD |
| Desired size | M | M |
| Seller color label | White | Ivory |
| Displayed price (SGD) | 30 | 15 |
| Price for desired size/color | 30, seller quote only | Unknown |
| Shipping/tax | Unknown | Unknown |
| Photo appearance | Warm cream | Cool white |
| Neutral reference in same lighting | No | Unknown |
| Physical color verification | Not obtained | Not obtained |
| Fabric composition / lining | Unconfirmed | Unconfirmed |
| Delivered item or approved physical swatch | None | None |

The displayed difference is SGD 15, but the selected-variant and landed-cost differences are unknown. The seller labels also differ. Neither photo establishes a physical match, or whether the garments share a factory or material.

## Distinguish photo appearance from specification

- Record the visible appearance with the source and capture date, without inferring a physical color from the picture.
- A trusted neutral reference under the same illumination can help assess color cast, but both the reference and the imaging conditions must be credible. Do not treat the garment itself as a white-balance reference when its color is the question.
- A different camera, mixed light, exposure, clipping, editing or display can change the apparent color. Adobe's [Camera Raw color documentation](https://helpx.adobe.com/camera-raw/desktop/using/make-color-tonal-adjustments-camera.html) explains neutral-reference adjustment and why processed JPEG temperature adjustments are approximations. Even a well-balanced photograph is not a physical inspection.
- If the color is important for a purchase, ask the supplier for a specific variant identifier, fabric specification and physical sample or agreed color standard. Keep an agreed swatch/reference separate from evidence of a delivered batch. Require independent confirmation of material, construction and actual quantity as needed.
- Keep review SKU labels if present. An unlabeled or unrelated variant review is not evidence for the intended color; a photo identical to another listing does not establish identical goods or seller provenance.

## A reproducible decision rule

Mark `physicalColorMatch` unknown until there is comparable approved or received physical evidence for the intended variants. Mark `priceComparison` incomplete unless both variant quotes and their price conditions are known; `landedCostComparison` is distinct. If A and B have different seller color labels, report that fact instead of silently translating them to the same label. Inform the buyer that the sample is a candidate, not a purchase recommendation.

For the fictional table: both sources are in the same currency; both target size M; the two listing IDs are distinct; only A has a quoted variant price; no physical color, factory, quality, stock or landed-cost equivalence is established. A cheaper displayed listing is only a lead for further verification.

## Where TubeText fits

For authorized Taobao/Tmall research, TubeText's [Taobao & Tmall product tool](https://apify.com/tubetext/taobao-tmall-scraper) documents title, product identifier, listing and detail prices, images, and optional public review samples with SKU description where exposed. Its documentation distinguishes `priceCNY` from `detailPriceCNY`; `priceVerified=false` does not verify checkout/SKU price. Review samples are incomplete (`reviewsComplete=false`). It returns bounded candidate lists, not the full market, and does not provide reliable anonymous image matching or verified SKU stock or sales. A separate storefront's information must come from its own authorized source; this guide neither supplies a Pinduoduo integration nor identifies equivalent products automatically. Check current pricing/terms and coverage before running. The worksheet is a manual evidence comparison, not an additional product feature.

No marketplace images were retrieved or altered for this example; no Actor was run and no product was purchased.
