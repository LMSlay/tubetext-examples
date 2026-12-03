# Compare a hotel stay total with what you pay today

“Pay at the property” does not tell you how much will be charged or reserved before arrival. [Expedia Group’s property-collect documentation](https://developers.expediagroup.com/rapid/lodging/booking/property-collect) distinguishes a card authorization from a charged deposit. Some rates collect deposits in advance; the documented amount may be refunded or applied to the payment at the property. Check the exact offer rather than assuming every deposit works the same way.

## Reconcile the amounts without double-counting

These are fictional prices in US dollars for the same room, dates, occupancy and cancellation terms. In Offer B the seller explicitly says the charged deposit is credited toward the stay. Offer C has a separate temporary hold that will be released.

| Offer | Stay total | Money charged now | Money still due for the stay | Temporary hold |
|---|---:|---:|---:|---:|
| A: pay in full now | $210 | $210 | $0 | None shown |
| B: credited deposit | $216 | $60 | $156 | None shown |
| C: pay at the hotel | $216 | $0 | $216 | $60 |

A has the lowest total. B charges less now, but that $60 is already inside the $216; it is not an extra fee. C has no charge now, but the authorization temporarily uses $60 of available balance or credit. Don't turn an unknown hold into zero or add a hold that will be released to the permanent trip cost.

1. Keep the displayed stay total, charged deposits, due dates, balance due, and separate authorizations in different fields. Record who collects each amount and the actual payment currency.
2. Verify whether a deposit is credited, refunded separately, or an additional charge. If that is not clear, leave the payment split unresolved rather than subtracting or adding it.
3. Match the seller, room and cancellation terms before comparing. [Check any mandatory fees in the displayed total](google-hotels-nightly-vs-stay-total.md) separately; a fee and a card hold are different.

Use the [TubeText Google Hotels output](https://apify.com/tubetext/google-hotels-scraper/output-schema) for documented public price snapshots, then read the payment terms at the seller. The public snapshot does not establish a deposit schedule, a card hold, the hold release date, or the final checkout price. No live checkout or Actor run was performed.
