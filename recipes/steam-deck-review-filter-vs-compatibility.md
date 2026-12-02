# Steam Deck review filter versus the official compatibility badge

Steam's [GetAppReviews documentation](https://partner.steamgames.com/doc/webapi/IUserReviewsService) defines `primarily_steam_deck` by whether the reviewer had played more than half their time on Deck **when they wrote the review**. It is not the device they typed the review on, nor is it Valve's compatibility result. For that result, check the [Steam hardware compatibility review](https://partner.steamgames.com/doc/steamhardware/compat) and the title's device-specific badge.

| Fictional review | Time on Deck at writing | Count in a majority-Deck cohort? |
| --- | ---: | --- |
| A | 6 of 10 hours | Yes |
| B | 5 of 10 hours | No: exactly half |
| C | Unknown; text mentions Deck | Unknown: a mention does not establish playtime |

For a support report, compare the Deck cohort with a same-window reference sample and report each count. Match language, review date range, purchase filters, and sort. If the comparison sample includes the Deck cohort, label that overlap rather than calling it a separate non-Deck group. Use review text to spot concrete issues, such as a launcher requiring touch input; neither review sentiment nor the cohort proves compatibility or bug prevalence. Check the current build and badge separately.

The [TubeText Steam Reviews Actor](https://apify.com/tubetext/steam-reviews-scraper) documents public review text and playtime. Its documentation is not evidence that it exposes the native majority-Deck filter or device-specific playtime. Use Steam's documented filter if that cohort is required. [Check Actor pricing](https://apify.com/tubetext/steam-reviews-scraper/pricing) before running. TubeText Labs maintains the Actor. Fictional example only; no API or Actor run.
