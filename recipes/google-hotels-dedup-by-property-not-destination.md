# Combine overlapping Google Hotels searches without counting the same property twice

Searching a city plus nearby neighborhoods can find more candidates, but one hotel can appear in several searches. [TubeText Google Hotels](https://apify.com/tubetext/google-hotels-scraper#tips) documents deduplication within each destination, not across overlapping destinations. Names alone are also not safe: two branches can share a brand and similar names.

1. Keep the original rows, with the search destination and position. These explain how you found each property.
2. For a property shortlist, group rows with the same nonempty `id` (documented as the Google Maps feature ID). Review a missing ID against the property link or location; do not merge every null ID or merge on the hotel name alone.
3. For a price comparison, keep dates, occupancy, currency and retrieval time. Don't collapse a new price observation, a different room/rate, or a different itinerary merely because the property ID is the same. Preserve seller-level offers if you requested them, and verify like-for-like terms at the seller before booking.

**Static example:** Two overlapping searches return 30 priced rows each. Among those 60 rows are 15 repeated property IDs across the searches, so your shortlist has 45 properties. Suppose 60 primary price events and one applicable Actor Start were charged, with extra booking-site offers off. The [Free-plan list estimate](https://apify.com/tubetext/google-hotels-scraper/pricing) is $0.18005 before credits. Reducing 60 exported rows to 45 in your spreadsheet does not retroactively change the billed event count. For actual usage, check the run's charge details rather than treating either shortlist size or returned row count as the invoice.

Sources: [TubeText output schema](https://apify.com/tubetext/google-hotels-scraper/output-schema) · [Google Hotel Center guidance on matching rate conditions](https://support.google.com/hotelprices/answer/6064419). The counts and costs above are illustrative; no live offers, charges or runs were tested.
