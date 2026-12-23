# Steam Curator coverage is not player review sentiment

A studio sending review copies and a player browsing curator recommendations are measuring different things. A recent [player discussion](https://www.reddit.com/r/Steam/comments/1yf8u2u/are_these_steam_curators_bots/) reported repeated curator wording; a separate [developer discussion](https://www.reddit.com/r/SoloDevelopment/comments/1yqstwa/depressing_4_years_of_development_and_released/) reported sending review copies but receiving little feedback. These are individual reports, not verified misconduct or a representative conversion rate.

## Keep three datasets separate

| Dataset | Suggested observation fields | What it can establish |
|---|---|---|
| Public player reviews | app ID, observed-at, language, recommendation, text, review date; source ID if available | Sentiment within the collected sample |
| Public curator recommendations | app ID, curator-group identifier or link, observed-at, recommendation type, text | Observed coverage by curator groups; repeated wording for manual review |
| Your own authorized Curator Connect records | app ID, group, as-of time, copies offered, copies accepted | Observed offer/acceptance counts, not gameplay or published coverage |

For the last two datasets, use Steam's own public curator pages and your authorized Steamworks dashboard respectively. Neither is a documented output of the [TubeText Steam Reviews Actor](https://apify.com/tubetext/steam-reviews-scraper). Do not try to join a curator group to anonymous player identities.

## Static example (all values fictitious)

One app, one time window:

| Curator group | Public text | Copies offered | Copies accepted |
|---|---|---:|---:|
| C1 | A tactical puzzle. | 2 | 1 |
| C2 | A TACTICAL  puzzle. | 1 | 0 |
| C3 | Best with friends. | 1 | unknown |

Suppose a second capture repeats C3 without changes. There are three unique observed groups, not four. Lowercase and collapse whitespace for comparison; C1 and C2 form one duplicate-text candidate cluster. Preserve original text, group and source links for manual inspection. Do not label a group a bot or infer shared ownership.

Separately, suppose the player-review sample has two recommendations and one non-recommendation. Player sample positivity is 2/3 (66.7%), **not** a combined percentage from those player and curator records. It is not necessarily the Steam store score. Four review copies were offered; one acceptance is confirmed and one group's status is missing. Report the observed count, not a complete acceptance rate. Even a confirmed acceptance does not establish that a recipient played the game or published anything.

## Use the existing player-review export for the right question

The [TubeText input](https://apify.com/tubetext/steam-reviews-scraper/input-schema) accepts game IDs, language, recommendation type, date and review limit. Keep the cohort fixed. Its [documented output](https://apify.com/tubetext/steam-reviews-scraper/output-schema) includes review text, recommendation, dates, review-time playtime and developer response. The optional AI report covers up to 300 reviews; the report and the export may have different sample sizes. Separate review, game summary and insights rows; only count valid review rows in the sample. The product does not document curator coverage, accepted copies or bot detection. Use your authorized source for those other records and leave missing values unknown.

For developer operations, the [Steamworks Curator Connect guide](https://partner.steamgames.com/doc/marketing/curators) explains the distinct offer workflow. A curator has no duty to receive, play or review a copy. Do not condition complimentary access on a positive review, or solicit or manipulate player reviews; see [Steam player review rules](https://partner.steamgames.com/doc/store/reviews). The [Steam user-review API](https://partner.steamgames.com/doc/webapi/IUserReviewsService) is a separate source.

This is a static data-design example, not an Actor execution, Steamworks integration, fraud test, paid customer case or sales attribution model. It uses no real account, private dashboard or personal profile data. Sources checked 2026-12-23.
