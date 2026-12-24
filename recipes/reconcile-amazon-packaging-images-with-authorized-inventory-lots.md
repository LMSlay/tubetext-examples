# Reconcile Amazon packaging images with authorized inventory lots

A seller may change retail artwork while warehouses still hold earlier packaging. In a [December 2026 discussion](https://www.reddit.com/r/FulfillmentByAmazon/comments/1ya2jak/changing_packaging_design_while_still_selling_old/), a private-label seller reported roughly six months of old-packaging inventory and a visually different new design, while saying the contents were unchanged. The seller asked when to update the listing images; no final result was established.

An [Amazon staff response in the seller forums](https://sellercentral.amazon.com/seller-forums/discussions/t/aea1db7c-5baf-4fd6-ac56-5ef73d7302bf) explains that material changes, including packaging, can require a new listing. [Another staff response](https://sellercentral.amazon.com/seller-forums/discussions/t/792e8916-f4be-46d8-af2c-557d0a7f8c34) cautions against relying on an unchanged UPC when a product has a material visual change. Confirm the exact catalogue treatment with the marketplace and manufacturer; a public image observation or a disclaimer is not authorization to edit a listing.

## Compare three independent evidence records

- **Public listing snapshot:** marketplace, ASIN, seller/offer where visible, capture time, displayed packaging image revision and product claims.
- **Authorized inventory evidence:** seller SKU, FNSKU, verified warehouse/lot reference, actual package revision and quantity by status. Record inbound, fulfillable, reserved and unknown separately. [Amazon's FBA inventory model](https://github.com/amzn/selling-partner-api-models/blob/main/models/fba-inventory-api-model/fbaInventory.json) distinguishes item identifiers, total quantity and fulfillable quantity. Its aggregate total does not certify the artwork on an inventory batch.
- **Catalogue decision:** verified manufacturer specifications, identity/packaging determination and any required marketplace review. Keep this decision separate from the quantities.

### Fictional inventory ledger

Assume the public listing shows the revised artwork, but the seller has independently verified the following inventory data. All counts and labels below are synthetic.

| Lot | Packaging | Fulfillable | Inbound | Reserved |
| --- | --- | --- | --- | --- |
| A | old | 80 | 0 | 5 |
| B | revised | 20 | 100 | 0 |
| C | unknown | 10 | 0 | 0 |

The listed fulfillable count is 110, not the aggregate 215 across all shown statuses. Only 20 of the 110 are verified revised packaging; 80 are old and 10 remain unknown. Even when the revised inbound shipment arrives, the old and unknown lots do not disappear. Do not predict which package a particular buyer receives from those counts alone. Reserve status and any further unfulfillable, researching or other stock should also be resolved before a cutover decision.

A hypothetical observation with 0 old fulfillable units but 5 reserved old units still warrants a check of those orders and remaining inventory. Missing lot classification is not proof that old inventory is exhausted. The catalogue decision remains independent even if every verified lot now has revised packaging.

[TubeText's Amazon product search output](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) documents public images and optional product details, seller and availability fields. It is useful for observing a listing-image change, not for proving the physical stock revision or determining an authorized FBA seller's exact stock quantities. Do not infer warehouse sell-through from displayed price, a monthly purchase badge or rating counts. Only use authorized lot records and current catalogue guidance for your own listing decision.

This is a static reconciliation example, not a live Actor run, stock movement, catalogue decision, or promise of marketplace approval.
