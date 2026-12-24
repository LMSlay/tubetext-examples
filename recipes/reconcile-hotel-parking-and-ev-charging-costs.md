# Compare hotel stays when parking and EV charging are separate costs

A hotel can have an inexpensive room, paid parking, no guaranteed parking space, and an independently priced charging station. Treat the room quote, vehicle stay and charging session as three related but separate observations.

This example uses fictional prices and vehicle requirements, not live reservations, a current tariff quote or a claim that a space can be booked.

## Collect the room quote and dated guest evidence

Use [Google Hotels Scraper](https://apify.com/tubetext/google-hotels-scraper) to compare a shortlist for the same check-in/check-out, occupancy, and currency. Preserve the hotel identity, date, source, quoted nightly/stay amount and the tax-and-fee flag when present. Optional booking-site offers can help preserve the seller context; a room rate is not automatically an all-in driving-trip rate.

Use [Agoda Reviews Scraper](https://apify.com/tubetext/agoda-reviews-scraper) for historical reports of parking access, long walks, charger outages, unexpected fees and hotel responses. The review source, stay month and publication time distinguish contemporaneous experience from stale reports. A review mentioning a cost is not an itemized current quote.

The tools' [hotel output schema](https://apify.com/tubetext/google-hotels-scraper/output-schema) and [review output schema](https://apify.com/tubetext/agoda-reviews-scraper/output-schema) do not promise current parking inventory, charge-station availability, charging tariffs, vehicle clearance, reserved spaces or final folio charges. Obtain these independently from the property, garage or charging network. Do not infer these fields from a general amenity label.

## Collect the access and price conditions

For a specific car and trip, capture with an effective date and source:

- Parking location and operator; on-site or off-site; distance and accessible route to entrance; compatible vehicle dimensions and any oversized surcharge.
- Guest eligibility, operating hours, night/24-hour/session billing, arrival and departure cutoffs, and re-entry rights.
- If reservable, a dated quote and explicit confirmation for the exact vehicle and time; a room confirmation does not itself reserve a parking space.
- Connector type, station access, opening hours, compatible vehicle, energy amount, charging per kWh or connected time, idle/overnight/parking charges, and taxes if known. A listing of a charging station is not a reservation or proof that a connector works.
- Whether the room offer already includes parking, and whether a separate third-party receipt is required. An authorization hold is not a final expense.

Examples of why the conditions differ: [Brookstreet Hotel's FAQ](https://www.brookstreethotel.com/faq) listed overnight guest parking with re-entry and additional charging costs, whereas [Parkhotel Rotterdam's FAQ](https://www.bilderberg.nl/en/rotterdam/parkhotel-rotterdam/information/?cci=1381476) described a per-night charge, availability-based self-parking without reservations, payment by session and supplements outside standard lodging times. [ChargePoint's FAQ](https://www.chargepoint.com/support/faqs) describes rates set by station owners, potentially including energy, duration or idle fees. Check the actual operator for the dates in question.

For US short-term lodging, the [FTC fees rule FAQ](https://www.ftc.gov/business-guidance/resources/rule-unfair-or-deceptive-fees-frequently-asked-questions) distinguishes mandatory charges from genuinely optional add-ons and explains final-price disclosure. A separately priced optional parking service need not automatically be included in the initial room-only quote. Other jurisdictions and booking arrangements may differ.

## Fictional comparison

Two adults, two nights, one EV, one arrival and one departure, 30 kWh desired. All known inputs below are in the same currency, assumed inclusive of applicable tax for this illustration.

| Candidate | Lodging total | Parking conditions | Charging conditions | Known subtotal / status |
|---|---:|---|---|---|
| A | $180 | $25/night, two nights; space unreserved, compatible car | $0.30/kWh for 30 kWh; no additional time fee | $239; space and charger availability not confirmed |
| B | $200 | Included two nights; written parking confirmation for this car | $0.20/kWh for 30 kWh; no additional time fee | $206; charger availability not confirmed |
| C | $160 | $20 per entry; two entries possible, no re-entry entitlement | Energy $0.30/kWh plus uncertain idle fee | $209 known subtotal for two entries; total unknown |
| D | $150 | Garage clearance 1.85 m; vehicle including roof box is 2.00 m | On-site charger | Incompatible; do not rank by room price |
| E | $170 | Paid parking, current rate missing | Public charger nearby; pricing unknown | Total unknown |

The cheapest displayed room is not necessarily the cheapest feasible trip. For C, the two-session parking charge is $40, not a nightly rate. If only one entry is made, the known subtotal becomes $189 under these assumptions; neither figure includes unknown idle costs. Do not set missing charges to zero or promise a parking space based on an advertised facility. If a parking or charging requirement is essential, keep candidates with an unconfirmed requirement explicitly provisional.

## Reconcile the actual bill after the stay

Retain the selected quote and written confirmation, then compare the dates and quantities on the actual authorized hotel folio, garage receipt and charging receipt. Do not count both the parking service and a hotel-folio rebill as separate charges if they represent the same transaction. Match by operator, receipt reference, time, amount, currency and billing unit; retain unsettled holds apart from cleared costs.

One historical example: a [City of Charlotte FY2017 employee expense audit](https://www.charlottenc.gov/files/sharedassets/city/v/1/city-government/departments/documents/audit/report/fy2018/18-11-employee-expense-reimbursements-fy-17.pdf#page=4), issued March 2018, documented overlooked parking on a personal card. This illustrates how an ancillary cost can disappear from a reimbursement calculation; it does not establish current hotel charges or the return on any software.

Another useful distinction: if a 21-night stay costs $28/night for parking, the extension is $588, not $588 multiplied by 21. Flag $12,348 for verification rather than treating a reported preauthorization as a cleared parking charge.

Check the products' current [hotel pricing](https://apify.com/tubetext/google-hotels-scraper/pricing) and [reviews pricing](https://apify.com/tubetext/agoda-reviews-scraper/pricing) before use: pricing events, optional offer/summary/AI events and Actor Start charges may differ. The examples above do not invoke either Actor, place a reservation or validate a real payment.
