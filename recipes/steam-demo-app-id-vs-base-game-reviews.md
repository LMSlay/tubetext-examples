# Keep Steam demo complaints attached to the demo after a store redirect

If an old demo link now opens the full game, don’t relabel your saved demo reviews as base-game feedback. The page a link opens today and the app the review was written for are two different records.

[Steamworks’ demo documentation](https://partner.steamgames.com/doc/store/application/demos) says a demo has a separate, associated App ID. A demo can have its own optional store page where players leave demo reviews. Disabling that separate page sends its old links to the base game's store page; that can happen without disabling access to the demo via the base game's page.

## A fictional working sheet

| Evidence | Source identity | What the row supports |
| --- | --- | --- |
| 4 of 20 archived reviews mention a missing tutorial | Demo App ID 901002, captured before the demo page was turned off | A complaint in that historical demo sample |
| Old demo URL now opens the base game's page | Requested 901002; landed on 901001 | A link destination change, not a new demo review |
| 2 of 30 current sampled reviews mention the tutorial | Base App ID 901001 | A complaint in that base-game sample |

These are not before-and-after rates for the same product. Reporting “tutorial complaints fell from 20% to 7%” would mix two different apps and samples. If the demo reviews can no longer be accessed, mark the current demo sample **unavailable**, not zero. If an export retains only an old title or a redirected link and no verified source ID, quarantine those rows rather than moving them automatically.

For each sample, store the source App ID, requested and final URL, capture time, and filters. Steam’s [public review query documentation](https://partner.steamgames.com/doc/store/getreviews) takes an App ID; use the intended app rather than the current landing URL as the dataset key. [TubeText Steam Reviews](https://apify.com/tubetext/steam-reviews-scraper) is for supported public review exports; this guide does not establish current demo-app support or recovery of inaccessible historical reviews. No Actor ran, and the numbers and IDs above are illustrative.
