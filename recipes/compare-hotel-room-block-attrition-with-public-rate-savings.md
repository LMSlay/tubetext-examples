# Compare hotel room-block attrition with public rate savings

A cheaper public hotel offer can reduce an attendee's lodging bill without reducing the organizer's contractual cost. Before moving rooms out of a negotiated block, separate the public quote, the room pickup, the commitment and the payer.

## 1. Read the actual room-block terms

A room night is one room occupied for one night. Ten rooms staying three nights represent 30 room nights, not ten. Princeton's travel office distinguishes courtesy blocks, which under its described arrangements release unused inventory without liability, from contracted blocks with a minimum usage commitment. Hilton distinguishes the date that unreserved inventory returns to public sale from financial obligations under the agreement. A cutoff date alone is not a waiver.

The signed agreement and amendments control which nights and bookings receive credit, how attrition is measured, the charge formula, deadline, cancellation provisions and any resale or mitigation credits. Do not assume a universal percentage. For example, the University of Virginia's published 2026–27 Guesthouse agreement summary specifies cumulative pickup and varying allowable reductions by time before arrival.

Sources: [Princeton group contracts](https://travel.princeton.edu/group-travel/meetings-events/types-group-contracts), [Hilton event planning glossary](https://www.hilton.com/en-gb/events/plan-an-event/), [Virginia Guesthouse contract summary](https://uvafinance.virginia.edu/sites/uvafinance/files/2026-05/Virginia%20Guesthouse-%20Executive%20Summary%20of%20the%20Contract%202026-2027.pdf#page=8).

## 2. Compare the same stay before considering the group commitment

[TubeText Google Hotels API](https://apify.com/tubetext/google-hotels-scraper/input-schema) provides public hotel quotes for requested dates, optional booking-site offers and calendar data. Keep the property, date, occupancy, currency, observed price and quote timestamp consistent. Verify rate inclusions, taxes, cancellation policy, checkout price and actual availability with the supplier; a public card does not guarantee a block of rooms.

Keep a separate authorized group ledger: contracted rooms by night, signed reductions, credited pickup, rate by night, approved off-block credits, cutoff and actual billed damages. The public API does not reveal private group rates, contracts, pickup, resale credits or invoices. A room released to the public does not prove it was resold.

## 3. Worked example: cumulative vs nightly shortfall

Fictional agreement with 50 rooms on each of two nights, $150 per occupied room night, 80% minimum pickup, and a stated $150 charge per qualifying missing room night. Ignore taxes and other terms solely for this example.

| | First night | Second night | Total |
|---|---:|---:|---:|
| Contracted room nights | 50 | 50 | 100 |
| 80% minimum under a nightly formula | 40 | 40 | 80 |
| Credited pickup | 50 | 30 | 80 |

If the agreement measures cumulative room nights, the shortfall is max(0, 80 - 80) = 0. If instead the agreement requires the minimum separately each night, the first night's surplus does not repair the second night's shortfall: max(0, 40 - 50) + max(0, 40 - 30) = 10 room nights. Under the hypothetical charge formula the fee is $1,500.

These are two different assumed contracts, not two charges to add together. A contract may instead calculate revenue, apply date-specific thresholds or other terms.

## 4. What if ten room nights move to a cheaper seller?

Use the cumulative contract above and assume the same organizer pays all 80 room nights. Suppose public offers at $130 per room night really are available for ten of them, with matching terms and no other fees.

| Scenario | Lodging | Attrition under example formula | Combined cost |
|---|---:|---:|---:|
| All 80 credited at negotiated $150 | $12,000 | $0 | $12,000 |
| 70 credited at $150; 10 outside at $130, not credited | $11,800 | $1,500 | $13,300 |
| Same ten outside, expressly credited under agreement | $11,800 | $0 | $11,800 |

Apparent rate savings of $200 become $1,300 additional combined cost if the outside bookings are not credited. If the contract credits those bookings and the hotel confirms their eligible pickup, the example fee disappears. Never assume credit based on sharing the same property name or on a public offer. Keep estimated fee exposure separate from actual invoiced damages.

If attendees pay for their own stays, report their out-of-pocket amounts and the organizer's liability in separate columns rather than presenting the attendee savings as the organizer's savings. Meeting-space concessions and cancellation liabilities can also change the comparison.

## 5. Reconcile before drawing a conclusion

Record the contract version and effective reductions, exact date and unit of the minimum, signed credit rules, actual hotel pickup report and final invoice. If those inputs are missing, mark the liability unknown. Use public prices only as a market reference, not evidence of group availability or the organizer's final obligation.

This is a static educational example and not contract advice, a live quote, an Actor run, a booking or a legal determination. Check the actual agreement with the authorized organizer and supplier before changing a booking.
