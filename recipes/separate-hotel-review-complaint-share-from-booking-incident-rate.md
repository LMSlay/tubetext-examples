# Separate hotel review complaint share from booking incident rate

A hotel's public reviews can help identify recurring problems for a daily operations briefing. They cannot tell you the proportion of all bookings affected by a problem unless you also have a suitable, separately authorized booking denominator.

*TubeText Labs. AI-written static method guide, based on public product documentation checked on 23 December 2026. All counts below are invented; no real guest data, hotel query, booking log or Actor execution was used.*

## 1. Define the public review observation

[Agoda's partner review-score explanation](https://partnerhub.agoda.com/how-review-scores-work/) describes scores based on guest submissions and invitations after checkout. Do not assume submitted review records cover every booking, cancellation, failed arrival or guest. Review eligibility varies by platform and situation.

The [TubeText Agoda Reviews output schema](https://apify.com/tubetext/agoda-reviews-scraper/output-schema) documents review records and optional hotel summary and insight records, with fields for source, score, text, review date and stay information when available. The [input schema](https://apify.com/tubetext/agoda-reviews-scraper/input-schema) describes a review limit per source and optional AI summaries. The reviews from other booking platforms that Agoda displays are not necessarily those platforms' entire review databases.

For a front-desk briefing, a complaint theme such as a reported check-in problem can be useful. Retain the source, property, publication period, available stay period, and the number of distinct returned review records with usable reviewed text. Keep ambiguous statements, duplicates and missing text visible. A report of an incident is not confirmation that it actually occurred. Do not link guests across sources or try to identify individual reviewers.

## 2. Calculate the review metric from its actual denominator

**Invented example, not an observed hotel.** A review export contains ten distinct review records that were published within the chosen reporting month:

| Review classification | Count |
|---|---:|
| Text reviewed; potentially mentions a check-in-access problem | 2 |
| Text reviewed; no such theme observed | 6 |
| No usable or reviewed text | 2 |
| Total returned review records | 10 |

The theme appears in 2 of the 8 reviewed-text records, or **25% of that reviewed-text sample**. Across the ten returned records, the two unreviewed or unusable texts have unknown theme status. This is a signal for investigation, not a 25% check-in failure rate. The total number of platform reviews shown in a hotel summary is also not the number of bookings.

## 3. Use a separate operational denominator only if you have it

A hotel that has authority to examine its own bookings can define a different question: among bookings scheduled to arrive in a reporting period, how many were confirmed to have failed at check-in under a documented definition? Include consistent rules for cancelled bookings, guest no-shows, provider-caused failures, and multi-room reservations.

For illustration only, assume the hotel has a complete aggregate list of 250 eligible bookings scheduled for arrival during a given period (cancellations before eligibility have been excluded). Statuses are mutually exclusive and the same booking is counted once:

| Arrival-cohort status | Count |
|---|---:|
| Confirmed to meet the check-in failure definition | 5 |
| Confirmed not to meet that definition | 235 |
| Outcome unresolved | 10 |
| Total eligible bookings | 250 |

The **confirmed incident share is 5/250 = 2%**. If all remaining unresolved outcomes could qualify, the possible share in that complete cohort is 2–6%. This is not an estimated probability range; it is a bound under the example's explicit completeness assumption. If the booking cohort or incident records are incomplete, do not report an upper bound or silently fill gaps with zero.

These two tables have different denominators. A review's publication month is not necessarily its stay or scheduled-arrival month. Even if the tables refer to the same property and calendar month, the 25% review result and the 2% booking result measure different things. Subtracting or averaging them is meaningless. Use aggregated and authorized statistics only, not reviewer-to-booking identity matching. In a competitor research report, the second table is normally unavailable; mark the actual booking incident rate unknown.

The example was checked locally for the returned and reviewed counts, confirmed and unresolved booking counts, and both calculated bounds. It does not verify a real hotel's service record.

## 4. Present both signals clearly

Give the operations team a review-theme shortlist with sample size, source, reporting period, unknown count, and representative permitted evidence. Keep any authorized operational incident metrics beside it as independently labeled aggregates. For example, a real hotel operator's [2025 annual report](https://www1.hkexnews.hk/listedco/listconews/sehk/2026/0429/2026042900923_c.pdf#page=93) describes reviews and guest surveys informing daily briefings, while separately documenting service complaints in departmental records. These complementary sources should not be confused.

Optional paid public review extraction: [TubeText Agoda Reviews](https://apify.com/tubetext/agoda-reviews-scraper). Check [current pricing](https://apify.com/tubetext/agoda-reviews-scraper/pricing), including review, hotel summary, optional AI insight and startup charges. This is a public review input, not a private booking feed, guest-survey system, incident tracker, evidence of fraud, or review-response integration.
