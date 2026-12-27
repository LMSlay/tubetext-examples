# Why are Steam players refunding? Separate reviews, refund reporting and telemetry

A launch can attract many buyers while the players who leave public reviews are only a small, self-selected group. Even for the same game and date range, a review complaint percentage is not a refund-reason percentage. Use each source for the question that it can answer.

## Establish the date window and product identity

The [Steamworks developer refund reporting guide](https://partner.steamgames.com/doc/finance/refunds) describes a report for a specific **package** in the developer's Sales & Activations Reports site. It offers week, month and lifetime views, reason categories and written notes from refund requests. The reported rate divides returns recorded in a period by purchases recorded in that period; purchases and returns may refer to different cohorts. A promotional sale can therefore inflate the later period's rate as sales fall but refunds arrive.

Use this report only for packages you are authorized to manage. Document app ID, associated package ID, reporting window, timezone and data capture time. Don't assume an app ID identifies every package or that public review activity matches the private report.

## Three distinct sources

| Source | Unit | Can help answer | Cannot establish by itself |
| --- | --- | --- | --- |
| Public Steam review sample | Unique review within the stated filters | What reviewers mention | Reasons all purchasers refunded; residency; causal conversion |
| Authorized developer refund report | Refunds and purchases in the specified package and period | Recorded refunds and stated refund reasons | A specific game's behavioral cause or purchase-cohort rate from the period totals |
| Authorized first-party gameplay telemetry | Instrumented session or event, with measured coverage | Reproduce and quantify behaviors in covered sessions | Whether any unlinked session resulted in a refund |

The [TubeText Steam Reviews API](https://apify.com/tubetext/steam-reviews-scraper) documents recommendation, text, review date, playtime, votes and developer reply. Its [input schema](https://apify.com/tubetext/steam-reviews-scraper/input-schema) supports date, language, recommendation and Steam-purchase filters. The optional English AI insights uses up to 300 reviews, not the entire buyer or refund population. The [output schema](https://apify.com/tubetext/steam-reviews-scraper/output-schema) does not promise the private refund report or gameplay telemetry. No such access is implied.

Respect the [Steam review usage guidance](https://partner.steamgames.com/doc/store/reviews): do not manipulate reviews, and obtain permission before using a user's review in marketing. Internal analysis requires suitable permission and careful handling of private notes; no individual matching between sources is required for this workflow.

## Fictional worked example

A made-up package P-A has two reporting weeks:

| Period | Purchases recorded | Returns recorded | Period refund rate |
| --- | ---: | ---: | ---: |
| Sale week | 100 | 10 | 10% |
| Following week | 30 | 18 | 60% |
| Both weeks | 130 | 28 | 21.54% |

The 60% is not proof that 60% of the 30 recent buyers refunded. Some returns could belong to the earlier sale. The arithmetic for the combined window uses totals, not an unweighted average of 10% and 60%. If purchases are zero, a rate with that denominator is undefined; retain the return count.

Suppose the second week also has a synthetic public review sample and synthetic authorized refund-reason data:

| Evidence | Sample | Topic |
| --- | --- | --- |
| Public reviews | 12 unique reviews | 4 mention matchmaking; 2 mention a crash |
| Authorized refund report | 18 returns, reason notes available for 15 | 6 notes mention matchmaking; 4 mention a crash |
| First-party telemetry | 60 instrumented sessions | 12 ended within a lobby without a match |

The review shares are 4/12 and 2/12. The note shares are 6/15 and 4/15, with three returns lacking a note in this fictional dataset. A topic can overlap with another; do not add them as mutually exclusive refund categories unless the source defines that property. Topics in reviews and notes are illustrative hand-coded labels, not official Steam reason categories. The session result is 12/60, not 12/18 refunds. Record all three denominators, coverage and missing values.

A reasonable **hypothesis** for the developer to investigate is whether players encounter matchmaking friction. Neither the matching topic names nor the session fraction establishes that matchmaking caused six refunds, or that changing it will prevent future refunds. Do not multiply 4/12 by 18 and claim the result as observed refund reasons, even when it happens to equal six.

## Review checklist

- Same intended app and exact package scope identified; app-wide and package-specific sources remain separate.
- Dates, windows, source filters, export version and data capture time recorded.
- Unique review count and note coverage shown. No inferred geography based on review language.
- Period rate distinguished from purchaser-cohort retention; sales lag kept explicit.
- Public review hypotheses cross-checked against authorized notes and reproducible game behavior.
- No causal claims, paid adoption claims, inferred sales volumes or net income from public review rows.
- No private report, personal identity or review marketing quote published without appropriate authorization.

Product and platform documentation checked December 27, 2026. This is a static analytical example with fictional numbers. No live Actor, game telemetry, private refund report or payment was accessed or run.
