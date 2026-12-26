# Compare supplier storefronts without confusing them with the contract or payment recipient

A high shop rating can help shortlist products. It does not establish which legal company will sign a contract, manufacture a product, issue an invoice, or receive payment.

## Keep evidence separate

For an authorized sourcing review, record the storefront and product URL, marketplace, observation time, displayed price and currency, and any available shop score. Add separate columns from independently verified records: registered entity ID, contract seller, invoice issuer, production site, inspection scope, and the currently approved payment instructions for this exact order.

Do not upload private invoices, bank details, or identity documents to a public dataset. Keep them in the buyer's authorized system.

| Fictional case | Public shop | Contract seller | Invoice / payee role | Buyer review |
| --- | --- | --- | --- | --- |
| A | Bright Shop, 4.9 | Entity A, verified registration | Entity A; approved order instructions match | Identity reconciliation complete; quality still unverified |
| B | Bright Shop, 4.9 | Entity B | Different treasury entity documented independently and accepted in this order's payment instructions | Separately review arrangement and protection |
| C | Golden Shop, 4.9 | Entity C | Recipient differs and explanation unverified | Pause for clarification |
| D | New Shop, no score | Unknown | Unknown | Insufficient evidence; do not infer fraud |
| E | Trading Shop, 4.7 | Entity E | Entity E; producer separately identified | Trader status alone does not indicate fraud |

These are invented examples, not real sellers, invoices, or actual API output. Even case A is not a guarantee that goods will arrive or meet specifications.

## Apply to a product shortlist

The [TubeText Taobao & Tmall product tool](https://apify.com/tubetext/taobao-tmall-scraper) documents keyword, product and shop searches with public title, price, shop, shipment-origin city and optional seller scores. Check its coverage summary and preserve search context. Use the public rows for candidate comparisons; they do not contain independently verified supplier registration, factory audit, exact contract, bank beneficiary, payment confirmation or shipment acceptance. It is not an Alibaba/1688 verification tool.

Treat a storefront alias or translation as a display label, not a legal identifier. A documented export agent or group treasury arrangement can explain a different payee, but any change to payment instructions requires verification through the trusted order channel. Do not infer transaction protection from a badge or from a successful public search. Review the actual platform's applicable payment rules separately.

## References

- [Alibaba supplier verification checklist](https://www.alibaba.com/resources/supplier-verification.html): registry, site, invoice, beneficiary and order scope.
- [Alibaba Verified Suppliers](https://activity.alibaba.com/page/verifiedsuppliers.html): third-party inspection scope and related reports.
- [TubeText Taobao & Tmall documentation](https://apify.com/tubetext/taobao-tmall-scraper): public product and merchant information, not private transaction records.

Static educational walkthrough, not a live run, a supplier endorsement, legal advice, or a payment authorization.
