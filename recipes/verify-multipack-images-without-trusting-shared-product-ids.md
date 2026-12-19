# Verify multipack images without trusting a shared product ID

An imported parent ID can link related offers without telling you what ships. Keep package quantity and image evidence on the specific retailer offer, not just on the base item.

| Synthetic observation | Acceptance decision |
| --- | --- |
| Offer A lists one bottle, hero image shows one | Variant/offer match can be reviewed |
| Offer B shares the base identifier with A but sells three; its hero image shows one with no context | Hold the image assignment and verify the bundle |
| Offer C lists a box of three with a labeled box and one open bottle | Preserve box and detail image roles; one visible bottle is not proof the shipment is one |
| Retailer export ZIP and preview look correct, live hero is older | Package is ready, storefront is not verified |

Use retailer, market, exact SKU or offer ID, pack count, packaging version, image role and observation time. Keep the listing title, visible packaging and source records separate. A parent GTIN or matching filename is not evidence they all share a hero asset. If exporting to CSV, write comma-containing option labels as a single quoted field and check a parser preserves the literal text and IDs when reopened.

Verify the retailer's actual image order after publication, not only the assets prepared for handoff. This is a static audit example, not an import, store edit or source of fulfillment truth. [The Prestige retail workflow](https://www.salsify.com/resources/case-study/prestige-consumer-healthcare-improves-strategy) documents why differentiating multipacks and previewing retailer-specific images can matter.
