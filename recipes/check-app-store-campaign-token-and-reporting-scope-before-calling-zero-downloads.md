# Check App Store campaign tokens and reporting scope before calling zero downloads

If your launch promotion has clicks but the campaign is missing in App Store Connect, don't replace the missing metric with zero. Separate a link configuration problem from the reporting thresholds, an incomplete time window, and later monetization.

## Three different gates

[Apple's campaign links guide](https://developer.apple.com/help/app-store-connect-analytics/acquisition/campaign-links/) and [dimensions reference](https://developer.apple.com/help/app-store-connect-analytics/reference/filters-and-dimensions/) explain the following conditions.

- Your app must already have analytics data before you can create campaign links in App Store Connect. Use Apple's generated provider token (`pt`) and a distinct campaign token (`ct`); inspect the actual published link after your landing-page redirect rather than relying on a link template.
- Campaign reporting needs at least a day from launch and initial downloads by five distinct users. Total downloads, clicks and repeat downloads are not substitutes for the first-time user requirement.
- Even when the campaign exists, each displayed metric has a minimum threshold of five in the selected reporting interval. The detailed exports can apply additional privacy protection; a missing or grouped row is an unknown, not evidence of no activity. Use a legitimate wider reporting interval when useful, without attempting to reconstruct suppressed individual data.

An App Store link containing `/us/` does **not** confine traffic to the US. Apple describes redirecting people to their local storefront. Track actual territory using the authorized aggregate report, not the URL's path. Compare sources over equivalent territory, device and date settings.

## Fictional dashboard preflight

These deliberately invented counts are inputs to a simple rule illustration, **not values recoverable from a hidden report**.

| Campaign | Hours since launch | First-time users since launch | Selected metric/count | Screening result |
| --- | ---: | ---: | --- | --- |
| A | 36 | 4 | Total downloads 14 (4 new + 10 repeat) | Campaign first-time gate not met |
| B | 12 | 7 | Total downloads 7 | Too early for campaign reporting |
| C | 36 | 6 | First-time downloads 3 in selected interval | Selected metric below threshold |
| D | 36 | 6 | Total downloads 9 | Documented minimum gates met; actual visibility still needs checking |
| D | 36 | 6 | Paying users 2 | A separate metric below threshold |

If a row is not available in the real report, record it as suppressed, delayed, missing, or configuration unresolved as appropriate. Do not guess which condition occurred without evidence. Recheck the valid campaign token and link first, then the reporting interval and filters. Keep total downloads, first-time downloads and paying users as separate columns.

Apple attributes a qualifying first download within 24 hours of use of the campaign link, and states that the most recent link receives credit for subsequent sales when multiple campaign links are clicked during the relevant window. Do not treat every click as an install or assign one purchase to all campaigns. An attribution report is not necessarily a randomized experiment. For profitability, compare independently verified proceeds, refunds and acquisition/operating costs on compatible windows. [Apple's metric reference](https://developer.apple.com/help/app-store-connect-analytics/reference/metrics-definitions/) defines paying users and proceeds separately.

## Where public reviews fit

[TubeText App Reviews](https://apify.com/tubetext/google-play-reviews-ai/output-schema) documents public review text, stars, date and app version where available. A review about a feature can motivate campaign messaging research. It does not tell you the reviewer's acquisition link, download source or paid conversion. The [Actor's documentation](https://apify.com/tubetext/google-play-reviews-ai) notes limited featured-review coverage on the current Apple storefront source, so don't treat those rows as a complete review population or join reviewers to private campaign analytics. Use authorized App Store Connect aggregate data to measure campaigns, and existing review exports for qualitative research.

Static checklist prepared December 29, 2026. No campaign, private report, app, link, or paid Actor run was created or changed. The count examples are synthetic, not a live Apple reporting test.
