# Compare hotel refunds at the time you might cancel

Two rates can both show a flexible cancellation label while exposing you to different costs. Compare the same property, stay dates, room, guest count and currency. Then ask: **If I cancel at my decision time, what am I still paying?**

Keep the stated cutoff and its original time zone or UTC offset. Convert it to the same clock as the decision time only after confirming the offset. A date without a time and zone is not enough. [Expedia Rapid's policy documentation](https://developers.expediagroup.com/rapid/lodging/shopping/constructing-cancellation-policies/) explains that a supplier's offset can differ from the property's local time and separately lists nonrefundable nights. A cutoff that hasn't passed does not necessarily make every night refundable.

| Fictional two-night rate | Before its stated cutoff | At Dec 24 10:00 UTC |
| --- | --- | --- |
| A: $130 total; cutoff Dec 24 18:00 +09:00 (09:00 UTC) | All nights refundable | Cutoff passed; consult the stated penalty. |
| B: $145 total; cutoff Dec 24 12:00 UTC | One $60 night is nonrefundable | $60 remains nonrefundable even though the cutoff hasn't passed. |
| C: $150 total; cutoff Dec 24 12:00 UTC | Both nights refundable | Fully refundable in this example. |

If your requirement is a full refund at 10:00 UTC, C is the only confirmed match in this example. A payment hold is a separate matter; neither a flexible rate nor a pay-at-property label proves that authorization will not occur.

[Booking.com's partner documentation](https://developers.booking.com/demand/docs/orders-api/cancellation-policies) explains that search or availability may show simplified policy information and that order preview or post-booking policy information is needed for a specific quote or reservation. Use [TubeText's Google Hotels Scraper](https://apify.com/tubetext/google-hotels-scraper) search results to shortlist, then confirm exact terms with the seller. These rates are illustrative, not live quotes or a booking test.
