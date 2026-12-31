# Check Marriott Nightly Upgrade Award status before repricing a hotel stay

A suite offered for cash may not be in the upgrade award inventory. A cheaper replacement booking also may cost you an upgrade that has already cleared. Separate the room rate, award status and the two cancellation clocks.

## Verify the rules for the exact stay

Read the current [Marriott Bonvoy terms](https://www.marriott.com/loyalty/terms/default.mi), Nightly Upgrade Awards section, and [award FAQ](https://www.marriott.com/loyalty/nightly-upgrade-awards.mi).

- Each night in an eligible single-room booking uses one award, including a free redemption night. Four awards do not cover a five-night booking.
- Only designated premium rooms/suites at participating properties qualify. A request is not a confirmed upgrade; a cash listing is not evidence of award inventory.
- Current full program terms and FAQ start availability checks as early as five days before arrival, except EDITION, Ritz-Carlton and St. Regis (three). The older [standalone award terms](https://www.marriott.com/reservation/nightlyUpgradeAwardsTerms.mi) still show three days generally; verify the actual reservation and current program terms rather than assuming an exact check hour.
- Around 2 p.m. **property local time** on the preceding day is the award decision/withdrawal cutoff. Outstanding requests that do not clear return unexpired awards. Before that cutoff a pending request can be withdrawn; removing a confirmed award requires cancelling the whole reservation. After the cutoff, cancelling a confirmed booking forfeits its awards. Unused confirmed awards on early departure are lost. Hotel rate cancellation terms are separate.

## Synthetic decision examples

An arrival on February 10, 2027 means the ordinary earliest check date is February 5, or February 7 in the exception brands; the award cutoff is February 9 at about 2 p.m. local. Do not convert these to a fixed UTC offset without checking the property's time zone.

| Situation | Classification |
|---|---|
| Five-night redemption, fourth paid night plus one free night; only four awards | Insufficient awards for the complete stay |
| Four-night stay; premium suite visible for cash | Check eligible upgrade pool and request status |
| Pending request on February 9 at 1 p.m. property time | Withdrawal may be possible while retaining the hotel booking |
| Confirmed request at 1 p.m.; keep original hotel booking | Cannot detach confirmed awards alone |
| Confirmed request at 1 p.m.; cancel entire booking | Check award expiry and hotel cancellation costs independently |
| Confirmed request at 3 p.m.; hotel rate still permits cancellation | Awards are forfeited even if the cash charge is zero |
| Extend confirmed stay one night | Separate booking and new award request; room change may be necessary |

Example: a four-night standard rate totals $800; the suite totals $1,240 under matched cash conditions. The observed $440 premium is not a realized saving while the upgrade is pending. A replacement standard rate at $740 appears to save $60; if cancelling forfeits four awards, that is a different proposition. At a **traveler-chosen illustrative** value of $25 per award, forfeiture costs $100 in opportunity cost and the $60 cash saving becomes a $40 disadvantage before other fees. This valuation is not Marriott cash value. Do not treat uncertain or expired awards as money.

## Build the comparison table

Use [TubeText Google Hotels](https://apify.com/tubetext/google-hotels-scraper) for public price discovery at matching dates, guests and currency. The [published output](https://apify.com/tubetext/google-hotels-scraper/output-schema) includes observed stay totals and optional vendor offers, not private award balances, award inventory or confirmed upgrade status.

Keep the public rate snapshot, full reservation terms, upgrade status, award expiry and count, property-local cutoff, actual cash cancellation quote and confirmed replacement room category in separate fields. A missing award status is unknown, not denied; no price implies no observed quote, not a sold-out award pool. Compare the full costs only after the booking provider confirms applicable terms, and never cancel a booking merely on the strength of a lower public quote.

Checked December 31, 2026. Static fictional examples only; no live booking, loyalty account or Actor run.
