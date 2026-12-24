# Reconcile hotel refundable deposits after checkout

A guest review saying “the hotel kept my deposit” is an investigation lead, not a payment record. The same reported amount could be an unexpired card authorization, captured cash/card security, an agreed incidental charge, a refund in transit, or an unresolved discrepancy.

For travel researchers and hotel guest-experience teams, the [TubeText Agoda & Booking.com Reviews API](https://apify.com/tubetext/agoda-reviews-scraper) supplies review text, source, score, room/stay details and other documented review fields, including hotel responses where available. It does not return reservation-specific transaction records or prove a refund. Use it to locate sampled complaints, not to calculate a deposit-return rate. Review, summary, AI and run-start billing can differ; consult the current Store pricing before running.

## 1. Determine which workflow applies

- Preserve the original policy and confirmation for the exact property, booking date, room offer and currency. A displayed damage deposit can be distinct from a damage-claim process. Booking.com's [customer terms, accommodation section](https://www.booking.com/content/terms.html) distinguish deposits collected by the property from damage requests through the platform.
- Agoda's [vacation-rental host guide](https://partnerhub.agoda.com/explore-hosting-resources/manage-your-vacation-rental-with-confidence-host-tools-from-agoda/) describes property-set refundable deposits disclosed in its policy. This is not evidence a particular requested transfer was approved or paid. If a request conflicts with the confirmed terms, verify through the official booking channel before paying.
- For an authorized booking integration, [Booking.com payment schedules](https://developers.booking.com/demand/docs/payments/payments-schedules) and [display guidelines](https://developers.booking.com/demand/docs/payments/payments-display) distinguish booking payment events from extra amounts collected at the property. A missing amount must stay unknown.
- A hotel may release an uncaptured authorization rather than issue a refund. Oracle's [hospitality payment interface](https://www.oracle.com/uk/a/ocom/docs/industries/hospitality/hosp-oracle-payment-interface-ds.pdf) documents these as distinct payment operations.

## 2. Keep three separate views

| View | Evidence | Not enough |
|---|---|---|
| Expected obligation | Booking confirmation, policy applicable at reservation, agreed extras | Review, brand name, today's listing for another offer |
| Property action | Authorized folio, processor event, deposit reference, documented application/refund or release | Checkout timestamp, generic refund promise |
| Guest outcome | Authorized redacted posted payment/credit or issuer-confirmed authorization status | Refund initiation or property release alone |

Normalize the property and reservation identifiers, deposit currency, policy timestamp, amount, payment type, provider event identity, event time, capture/refund reference, and evidence status. Each category is an illustrative research field, not a TubeText output field. Only use records you are authorized to access, minimize identifiers, and never collect card numbers or security codes into review datasets.

## 3. Synthetic reconciliation worksheet

Assume one prepaid $80 room and an extra $100 deposit, same currency, no fees or FX. These examples are invented; no real payment or Actor was executed.

For captured deposits, unresolved captured principal = posted captured deposit - confirmed posted refunds - documented agreed application to charges. Keep uncaptured held funds in a separate column. Do not count a hold release as a posted refund.

| Case | Captured | Posted refund | Agreed application | Hold outstanding | Unresolved captured principal | Check |
|---|---:|---:|---:|---:|---:|---|
| Authorization released, issuer confirmed | 0 | 0 | 0 | 0 | 0 | Closed, no refund needed |
| Authorization still pending | 0 | 0 | 0 | 100 | 0 | Funds still unavailable |
| Deposit collected and fully refunded | 100 | 100 | 0 | 0 | 0 | Matched refund |
| Property promises refund, guest posting not verified | 100 | 0 | 0 | 0 | 100 | Pending evidence, not confirmed loss |
| $30 agreed incidental applied, $70 refunded | 100 | 70 | 30 | 0 | 0 | Matched; stay cost now $110 |
| $70 refunded, no supported $30 deduction | 100 | 70 | 0 | 0 | 30 | Requires review |
| Same $100 refund event appears twice | 100 | 100 | 0 | 0 | 0 | Deduplicate on provider event/reference, not amount alone |
| Review says “fee” without any records | unknown | unknown | unknown | unknown | unknown | Do not guess |

Room cost plus deposit is not automatically final cost. In these examples, the room can cost $80 while $180 of funds are needed temporarily; the agreed $30 incidental changes final cost to $110. A release or refund initiated by a property is not necessarily available in the guest account yet. Never promise a universal release deadline.

## 4. Use public reviews to prioritize a real audit

Group candidate complaints by verified property, stay month and source; separately flag requests before arrival, holds after checkout, captured-not-returned claims, and ambiguous descriptions. Preserve original text and review date; do not merge different properties sharing a brand. Select samples for authorized follow-up and compare against the applicable booking policy and redacted financial evidence. A guest report of a refund can be recorded as a report, not independently confirmed settlement. Mark unmatched and unknown rows rather than treating absent evidence as zero.

The public review sample cannot establish the total number of stays, deposits, captures, or refunds. This worksheet is a static example, not a payment integration, an automated refund service, or evidence of how a particular hotel handled funds.
