# Reconcile 2027 Amazon promotion activity with monthly fee billing

A February payment-report deduction does not necessarily mean a February promotion cost. When comparing Amazon products and promotions, keep the economic period and the statement posting month separate.

## Check the US policy dates

Amazon's [2027 US fee update](https://sellercentral.amazon.com/help/hub/reference/external/G201411300?locale=en-US) announces monthly promotion billing beginning February 2027. Amounts previously expected to post in January are deferred to the first February cycle. The relevant rules differ by promotion type:

- [Coupons](https://sellercentral.amazon.com/gp/help/external/GM2HYLSWFBZ267BB): $5 fixed plus 2.5% of qualifying redeemed sales, capped at $2,000 for the variable component.
- [Buy X, Get Y](https://sellercentral.amazon.com/help/hub/reference/external/GWEBSGYZT6XGYNYL): from January 15, 2027, a $5 initial charge and 2% variable fee, with a $2,000 variable cap. An [Amazon employee's clarification](https://sellercentral.amazon.com/seller-forums/discussions/t/0c9f1068-34af-4856-89cf-b34a5da62fc3?mons_sel_locale=en_US) says the creation date determines applicability: promotions created before January 15 are not subject to this new fee. Verify the actual promotion record, particularly if it was edited or recreated.
- Both types have the initial charge in the following monthly billing cycle after creation, and the sales-related charge follows the month of qualifying sales. Monthly charges are scheduled after the 10th; this is not a guaranteed cash arrival date.
- [Deals](https://sellercentral.amazon.com/help/hub/reference/external/G202111590?language=en_us) and [price discounts](https://sellercentral.amazon.com/help/hub/reference/external/GVZXV3WZFCBR3VL2?locale=en-us) instead post their applicable fee components in the cycle after the promotion ends. Use the current fee schedule for the actual type and event.

Coupon and Buy X, Get Y fees use the discounted transaction price. They are distinct from the budget funding the customer's discount; a returned product does not automatically undo these promotion fees. Exemptions, taxes, cancellation and same-day creation rules need to be checked separately. Overlapping promotion types may charge separately.

## Worked reconciliation (illustration only)

Suppose two qualifying **separate** promotions are created March 23 and end April 7, 2027. All amounts are hypothetical USD redeemed sales **after** the discounts. Both promotions run; no exemptions, taxes or adjustments apply and the caps are not reached.

| Promotion | March qualifying sales | April qualifying sales | Fixed fee | March variable | April variable | Total fee |
|---|---:|---:|---:|---:|---:|---:|
| Coupon C1 | 2,000 | 800 | 5 | 50 | 20 | 75 |
| Buy X, Get Y B1 | 1,500 | 500 | 5 | 30 | 10 | 45 |
| Total | 3,500 | 1,300 | 10 | 80 | 30 | 120 |

For a management-cost estimate, allocate $90 to March and $30 to April (the fixed fee is incurred for these March-created qualifying promotions). Under the announced monthly billing timing, expect the $90 in the April cycle and $30 in the May cycle. A statement-only March report could show zero for these promotions, even though their estimated fee cost is already $90. April's estimated $30 cost is not the same as the $90 statement deduction.

Join estimated obligations to actual payments using the promotion ID, type, marketplace, eligible sales month, creation/end dates and billed fee component. Reconcile differences, exempt or cancelled promotions, caps and taxes from actual seller records. Do not charge the flat component again each month or reset the cap for each invoice by assumption. Never subtract a customer discount again from revenue already net of that discount.

## Where public product data helps

The [TubeText Amazon Product API](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) provides public pricing, list-price, coupon and product signals to help shortlist comparable ASINs. Save the exact marketplace, buyable ASIN, public price and observation time. Treat the coupon signal as public observation only; it does not establish your promotion ID, creation date, actual redemption sales, charged fees, or realized net margin. Use authorized Seller Central reports for those fields. Public scrape rows are not an invoice or private sales record. Product/detail and Actor start fees may apply.

Sources checked December 31, 2026. This is a static educational worksheet; no live Actor, seller account, transaction or promotion was run. Recheck official rules before applying the 2027 schedules.
