# Separate originating reviews from storefront placements

One review can appear on a brand site and multiple retailers. Count those appearances as separate placements, but don't create multiple support tickets when the placements carry the same verified origin.

| Synthetic input | Origin decision | Placement decision |
| --- | --- | --- |
| Brand review R17 and retailer copy explicitly linked to brand R17 | One originating review | Keep both storefront rows |
| Retailer post has the same short text but no origin link | Origin unknown; do not merge | Keep its own storefront row |
| Retailer ID R17 exists in a different system | Separate identifier namespace | Keep both placements |
| Storefront copy is removed | No evidence the source was removed | Mark only that placement gone |

Use an exact provider and origin ID, with documented linkage, for a duplicate decision. Retain store/product/locale identifiers and observation time separately. If a storefront omits IDs, use matching text only as a review cue, not as proof of shared origin. A confirmed product mapping links product records, not review identities.

Track verified unique originating reviews, unknown-origin observations and observed storefront placements as three separate totals. Route an issue once when already linked to an existing support case; keep every source where it was observed. Do not publish reviewer data or copy review text to another storefront from this worksheet.

This is synthetic export QA, not a syndication utility. [Yotpo's retail-syndication matching guidance](https://support.yotpo.com/docs/product-matching-tool-for-retail-syndication) documents why even product matching can require explicit evidence instead of a raw identifier join.
