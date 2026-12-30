# Compare AWD carton-level inventory exit fees with FBA unit-level fees

A supplier shortlist based on cheap unit prices can still leave costly excess stock. When comparing exit options, record whether the stock is in Amazon Warehousing and Distribution (AWD) or Fulfillment by Amazon (FBA). Cartons and units are different billing measures.

## 1. Identify the applicable stock, service and date

Amazon's indexed US [AWD removal and disposal fee help](https://sellercentral.amazon.com/gp/help/external/GC47WVNRJYBAJA55) documents the return and disposal services beginning December 15, 2026. A return involves box-level processing and transportation dependent on the shipment, whereas destruction uses cartons. The published effective March 1, 2027 AWD disposal rate is $4.80 per carton; the period from December 15 through February 28 is described as having no disposal fee. Starting February 1 the return processing and transport charges are consolidated in the removal fee. The separate [AWD operations help](https://sellercentral.amazon.com/help/hub/reference/external/G45FYHT52YXTC75R) says the earlier MCD billing treatment continues until Jan 31. Another indexed fee help text references Jan 30; check the actual service date and account fee preview for a boundary-date order instead of assuming which treatment applies. The [AWD fee schedule](https://sellercentral.amazon.com/help/hub/reference/external/GAYG62Q3MPE6STFS) also documents an adjustable transportation surcharge and the aged tier taking effect March 1. Verify any applicable surcharge in the authorized quote, not by guessing its application.

These are US references; some direct help pages require sign-in. Verify current dates, class, actual packaged weight, carton content, regional availability, status and applicable rate in your own account. Do not apply AWD rates to FBA stock or treat an Amazon-wide average saving as a rate for your own shipment.

## 2. Worked example (fictional, not a removal or disposal request)

Assume 12 eligible AWD cartons of one SKU, with 24 units and 18 lb per carton. A post-February return has the published $1.55 processing fee per box and, solely for this illustration, an all-in transportation quote of $0.20 per lb. This per-pound rate is not a quoted or published Amazon tariff.

| Item | Calculation | Amount |
|---|---|---:|
| Physical units | 12 × 24 | 288 |
| Shipment weight | 12 × 18 | 216 lb |
| Box processing | 12 × $1.55 | $18.60 |
| Hypothetical transport | 216 × $0.20 | $43.20 |
| Estimated return fee | $18.60 + $43.20 | $61.80 |
| Return fee per physical unit | $61.80 / 288 | $0.215 |
| Illustrative AWD disposal from March 1 | 12 × $4.80 | $57.60 |

Mistaking the disposal rate for a unit charge gives 288 × $4.80 = $1,382.40 instead. The actual estimated disposal cost per unit in this fixture is $0.20. If an authorized post-February transaction shows one combined $61.80 removal charge, do not add the two constituent estimates again to make $123.60. Match posted charges to the shipment or order, and leave unposted costs as estimates.

## 3. Compare expected recovery, not only the fee

For the same inventory, suppose return and resale would recover $80 total after all other incremental handling, sales, delivery and expected loss costs, but before the AWD return fee. The estimated incremental recovery is $80 − $61.80 = $18.20. Post-March disposal has no resale recovery and a $57.60 fee, or −$57.60 before any other cost. The return alternative differs by $75.80 in this fixture. A lower price on disposal is not a complete economic decision. Original inventory acquisition cost is sunk for the exit comparison, but belongs in the full SKU profit report. Compare holding costs and recovery risk independently; neither alternative guarantees actual resale value.

Check that the cartons are actually available in the selected distribution center. The operations guidance distinguishes returning stock to an eligible warehouse, replenishing FBA and moving it through MCD. Canceled units remain subject to storage cost. Return and disposal orders cannot normally be canceled after submission, and disposal is irreversible. Do not infer completion from a quantity removed from available stock. Keep requested, accepted, shipped/disposed, received and fee-posted quantities separate.

## 4. Connect to sourcing evidence

[TubeText Amazon Product Search](https://apify.com/tubetext/amazon-product-search-scraper) and [supplier image search](https://apify.com/tubetext/alibaba-yiwu-image-search) are public sourcing references; use them only for authorized market and candidate observations. Public quotes cannot establish your AWD/FBA stock, actual fee tier, shipment weight, accepted quantity, receipt or seller's recoverable value. Join those from authorized inventory, order and payment records. Check the exact product identity, case pack and unit count rather than converting a listing's price to warehouse value automatically.

This is a static example, not an actual Amazon account, fee quote, order, disposal or Actor run.
