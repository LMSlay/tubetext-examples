# Compare supplier tooling charges separately from recurring unit prices

A supplier's public MOQ and unit-price band can help shortlist similar products. For a customized mold or fixture, however, two quotes with the same appearance can have very different one-off costs, recoverable amounts, future prices, and rights to use the tool.

## Static worked example

All numbers are invented, in USD, for the same specification. Freight, duty, taxes, quality losses, financing and maintenance are excluded; add these separately to a real landed-cost model.

| Field | Quote A | Quote B |
|---|---:|---:|
| Base production price | $4.00 | $4.00 |
| Upfront tooling payment | $3,000 | $0 |
| Tooling recovery per eligible accepted unit | $0 | $1.50 |
| Recovery cap | Already paid upfront | $3,000 |
| Recurring price after full recovery | $4.00 | $4.00, only if contract confirms |
| Tool ownership / transfer rights | Must confirm in writing | Must confirm in writing |

For this **example only**, B charges $1.50 on the first 2,000 eligible accepted units, then explicitly drops to $4.00. Let `q` be the cumulative eligible quantity.

- A cumulative purchase cost: `4*q + 3000`.
- B cumulative purchase cost: `4*q + min(3000, 1.5*q)`.
- B's unrecovered tooling balance: `max(0, 3000 - 1.5*q)`. This is a tracking balance, **not automatically a debt** if the order stops; read the termination/true-up clause.

| Accepted units to date | A total | B total | B tooling recovered | B remaining |
|---:|---:|---:|---:|---:|
| 800 | $6,200 | $4,400 | $1,200 | $1,800 |
| 2,000 | $11,000 | $11,000 | $3,000 | $0 |
| 2,500 | $13,000 | $13,000 | $3,000 | $0 |

If the buyer ends B after 800 units and the signed contract requires a $1,800 shortfall payment, total cost becomes $6,200, rather than $4,400. If there is no such obligation, don't add one by assumption. If the post-recovery unit price is not documented, the second 500 units in the 2,500 case cannot be valued at $4.00 with confidence.

For a batch of 600 accepted units beginning when B has already recovered $2,550, the remaining recovery is $450. Invoice for that batch in the modeled contract: $2,400 base + $450 tooling = $2,850 (not $3,300). For a real invoice, reconcile accepted eligible units and prior recovery rather than multiplying all ordered or shipped units by the premium.

## What to record before placing a PO

- Exact product revision, drawing/specification, tool ID, approved sample and acceptance milestone.
- Base unit price; tooling amount, upfront payment, per-unit recovery, eligibility and cap; written price after recovery.
- Current recovery ledger with accepted quantity, invoice IDs, credits and remaining balance. Never count a refunded or credited premium twice.
- Ownership of physical tooling; separate rights to use the design or CAD files, exclusivity, location, maintenance, useful life and release/transfer terms. Paying a tooling invoice by itself does not establish all these rights.
- MOQ, order-specific quantity, freight, packaging, Incoterm, currency, delivery and payment conditions. Distinguish confirmed terms from missing terms.

Actual agreements vary. For example, [ZF's tooling purchase terms](https://www.zf.com/site/supplierboard/media/zf_media_import/document/corporate_2/downloads_1/downloads/ZF_Tooling_Terms_and_Conditions_of_Purchase.pdf) separately address funding by lump-sum or piece-price recovery and ownership. [TAI's published auto-parts purchase terms](https://www.taiamerica.com/wp-content/uploads/2023/11/TAI_General_Terms_and_Conditions_for_Purchase_Auto_Parts_FORM3_11212023_Final.pdf) provide a contract-specific mechanism for incompletely recovered buyer tooling. These are examples of actual buyer terms, not a universally applicable contract or legal advice.

## Where TubeText fits

[TubeText Alibaba & Yiwu Supplier Finder by Image](https://apify.com/tubetext/alibaba-yiwu-image-search) can take authorized public product photo URLs and return similar public supplier listings, price and MOQ where shown. The [output schema](https://apify.com/tubetext/alibaba-yiwu-image-search/output-schema) describes the available fields. Treat search similarity as a candidate, not confirmed factory identity, identical tool, or proprietary-design permission.

Export those candidates into an RFQ comparison sheet. Fill the tooling schedule and terms only from a verified written quote and approved contract. The Actor cannot read private supplier negotiations, prove ownership/transfer rights, validate invoices or guarantee recurring prices.

This is a static calculation example, not an Actor run, supplier quote, actual order, or guaranteed saving. Use only authorized data and follow applicable marketplace rules.
