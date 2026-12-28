# Compare competitor app-review themes without letting one large app dominate

The question "what do competing apps' customers complain about?" can have two different denominators. A pooled review sample describes the collected text rows; an app-level benchmark describes the apps in a defined comparison group. Neither is Google Play's own category benchmark.

## Freeze the comparison first

Record the Google Play package IDs, storefront and requested language, exact date window, sort, cap, and whether all star levels were retained. Keep those fixed on the next collection. Use the same coding rule for each theme and count a review at most once per theme. Unavailable text, missing dates, collection failures, and genuine zero theme mentions are separate states.

For your own app, start with [Play Console's ratings and review reports](https://support.google.com/googleplay/android-developer/answer/138230?hl=en). Google's topic benchmark uses English reviews and its own theme categories, and the report is private to the developer. [Peer-group documentation](https://support.google.com/googleplay/android-developer/answer/10771707?hl=en) separately describes comparisons of public ratings, grouped private metrics, and selected peers. Do not label a custom public-text calculation as an official Google benchmark or use it to infer a peer's private metrics.

For a specified set of public competitors, [TubeText's App Reviews API input](https://apify.com/tubetext/google-play-reviews-ai/input-schema) accepts multiple app IDs, newest-first sorting, a start date, and a cap per app. Use all star ratings for an overall sample theme share; use the [CSV workflow](google-play-competitor-reviews-csv.md) for separating review rows from summaries and status rows. Turn optional AI off initially. The cap is not a completeness guarantee, and the requested language/storefront is not the user's residence.

A real illustration of the importance of cohort definitions: [a 2026 medical-education app study](https://mededu.jmir.org/2026/1/e107560) collected 498,760 retrievable reviews across ten stores but analyzed a screened subset of 232,598. Its historical app cohort excluded unavailable older apps. Report raw and retained denominators distinctly; TubeText's two-store support does not reproduce that study's ten-store collection or research methods.

## Worked example (fictional)

One shared UTC date window, one fixed theme: login problems. After applying the same filters and reviewing retained text:

| Peer | Usable reviews | Mentions login | Sample share |
| --- | ---: | ---: | ---: |
| A | 200 | 40 | 20% |
| B | 50 | 20 | 40% |
| C | 10 | 6 | 60% |
| D | unavailable | — | unknown |

- **Pooled:** 66 / 260 = 25.38%. This answers how often login appears among the collected usable rows; A contributes most of them.
- **App median:** median(20%, 40%, 60%) = 40%. This describes the central observed app-level share, not the median customer experience.
- **Coverage:** 3 of 4 planned peers. C has only ten rows; don't treat its estimate as precise. D is not a zero.

If your own matched public sample has 30 login mentions among 100 rows, its 30% is above the pooled number and below the app median. Neither statement contradicts the other. Both comparisons are descriptive, not proof of an app's relative quality or installed-user complaint rate.

## Compare the next snapshot

1. Preserve the original app list and per-app counts; look at within-app changes before pooled changes.
2. If D becomes available, show the original common three-peer trend separately from the expanded four-peer snapshot.
3. Distinguish no matching review after a successful collection from an unavailable collection. A successful sample with valid reviews and no theme mentions has a 0% share; zero usable rows has no calculable share.
4. If an app hits its cap before reaching the date cutoff, flag the window as incomplete and avoid declaring that peers' complete review volumes differ.
5. Report which peers were included, denominators, collection dates, sample scope, and tagging method. Never use a small review sample to estimate installs, churn, revenue, or private rating impacts.

See [current event prices](https://apify.com/tubetext/google-play-reviews-ai/pricing) before running. Optional English AI insights use up to 300 recent reviews per app; they are not the peer median computed above and are not a substitute for matching the raw samples.

*TubeText maintains this educational guide. All numerical examples are fictional; this is a calculation check, not a live Actor run, paid-customer finding or validated platform performance.*
