# Distinguish an expired flight hold from paid ticket issuance

A low fare from a search API is not a reservation. A reservation locator is not necessarily evidence of ticket issuance, and even a field saying payment is no longer awaited can be ambiguous.

## Record separate states

For a provider that supports deferred payment, keep the order identifier, itinerary and party, original price and currency, current provider quote, price guarantee deadline, last time payment is accepted, payment receipt/status and the issued travel documents. Keep these records private and match them to the correct order and passengers.

[Duffel's hold-order guide](https://duffel.com/docs/guides/holding-orders-and-paying-later) documents two distinct deadlines. The guarantee can end while the seat hold is still open; the quoted price may then change. If the payment deadline passes unpaid, the airline releases the held space and the awaiting-payment flag becomes false. The same flag is false when a completed payment succeeds. The guide recommends retrieving the order to check the flag **and** issued documents. [Duffel payment documentation](https://duffel.com/docs/api/v2/payments/create-payment) distinguishes pending, failed and successful payment and warns that an error on payment creation can leave the airline-side outcome uncertain; reconcile with the provider before attempting another payment.

These are provider-specific examples, not a universal booking status vocabulary. [Amadeus Self-Service's FAQ](https://admin.developers.amadeus.com/self-service/apis-docs/guides/developer-guides/faq/) separately describes reservations queued for ticketing via a consolidator. Verify the actual issuing provider's procedure and the correct itinerary before drawing a conclusion.

## Static example

All order IDs, times and prices below are fictional. Assume a two-adult trip and a ticketing workflow requiring issued travel documents for both travelers. Times are UTC.

| Order | Latest evidence | Interpretation |
| --- | --- | --- |
| A | 09:30, awaiting payment, price guaranteed until 10:00, pay by 12:00, £420 | held; price guarantee currently active, not paid or ticketed |
| A | 10:15, awaiting payment, current price £450, prior guarantee expired, pay by 12:00 | held but repriced; £30 more, not ticketed |
| A | 12:05, awaiting payment false, no payment or documents, provider confirms hold released | expired unpaid; do not count as a sale |
| B | payment pending; awaiting payment false; no documents | unresolved, not evidence of issuance or expiry |
| C | payment succeeded, awaiting payment false, two traveler documents issued and matched to itinerary | issuance supported for both travelers at this observation |
| D | payment succeeded, awaiting payment false, one traveler document only | incomplete evidence for the party; reconcile remaining traveler |
| E | payment attempt returned an ambiguous error; no updated order data | unknown; reconcile rather than creating a duplicate purchase |

Do not reuse the old £420 quote after the guarantee expires. Do not assume new price £450 is already paid. A search result or payment authorization alone should never become an issued-ticket count. A canceled, exchanged, or otherwise superseded document does not establish current transportation; check its current status before relying on it.

## Where public fare data fits

[TubeText Google Flights Scraper](https://apify.com/tubetext/google-flights-scraper/output-schema) documents flight and price observations, with optional booking choices for eligible searches; use those to compare candidate itineraries before booking or refresh a price observation. The public schema does not establish private reservation ownership, card settlement, payment status, hold expiry or issuance. Read these from the authorized booking/provider record, not the public fare scrape. This is a static decision example, with no Actor run, payment, reservation or issuance performed.
