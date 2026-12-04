# Check the currency you'll be charged for a hotel stay

Two hotel listings shown in dollars can require payment in different currencies. A converted display price is useful for shopping, but it isn't necessarily the amount or currency the seller will collect.

[Booking.com's Demand API examples](https://developers.booking.com/demand/docs/accommodations/pricing-examples) distinguish the accommodation currency from the booker's requested display currency. They also explain that a conversion can change before the order is completed. The API's [order preview guide](https://developers.booking.com/demand/docs/accommodations/prices-accommodations) separates the stay total from what Booking.com collects online; a payment at the property should be checked separately. These are examples of why to preserve both figures, not rules for every booking site.

## Worked example: the same room, two payment terms

Both fictional offers cover the same dates, guests, room, taxes and cancellation terms. As explicitly stated by their hypothetical sellers:

| Offer | Display | Amount the seller expects to collect |
| --- | --- | --- |
| A | About US$198 at US$1.10 per euro | €180 at the property |
| B | US$202 | US$202 online |

At that first rate, A looks US$4 cheaper before any card fees. At US$1.15 per euro, the same €180 would be about US$207. The ranking flips without the hotel changing its euro price. The rates in the example are not exchange-rate quotes.

For each offer, keep the original total and currency, any converted figure and when you saw it, who collects each charge, and the currency shown in the seller's final payment terms. If the charge currency is missing, mark it unverified rather than guessing from the currency selector. Never add the original and converted versions of the same charge together.

Use a saved [TubeText Google Hotels Scraper](https://apify.com/tubetext/google-hotels-scraper) result to find the booking option, then check the seller's own terms. An observed price is not proof of the eventual amount settled by a card issuer, and this guide doesn't assume the export includes charge currency or payment terms. See also [stay total versus what you pay today](hotel-pay-now-vs-pay-at-property.md). No booking or Actor run was made.
