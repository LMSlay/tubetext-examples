# Verify Steam game IDs before comparing originals and remakes

A title search is useful for discovery, but a remake and an original can have different player feedback. Check the application identity before buying a review export or scheduling a repeated collection.

## Build the game list first

Valve's [application documentation](https://partner.steamgames.com/doc/store/application) identifies applications by a unique App ID. For example, Steam has distinct store pages for [Resident Evil 4 (2005), App ID 254700](https://store.steampowered.com/app/254700/) and [Resident Evil 4, the 2023 remake, App ID 2050650](https://store.steampowered.com/app/2050650/). These are real catalog identities, not a claim about the order of search results today.

1. Keep a manifest with the requested title, intended edition, verified App ID and source link. If two candidates remain, hold the title until you can choose; do not default to the first match.
2. Use the exact App IDs as collection inputs after confirmation. Deduplicate inputs by ID, not display title. A variant URL pointing to the same ID is not an additional game.
3. Compare the returned `gameId` to the manifest before accepting review, summary or insights rows. Retain errors and absent IDs separately. An unexpected ID or a missing ID cannot demonstrate a successful collection for the expected game.
4. Keep results separated by game ID and match language, date and sort for comparisons. Do not merge the original and remake merely because their titles are similar.

## Worked example (fictional output)

Suppose the approved IDs are 254700 and 2050650. A sample export contains seven rows:

| Type | gameId | Status | Decision |
| ---- | ---- | ---- | ---- |
| review | 254700 | ok | original review |
| review | 2050650 | ok | remake review |
| review | 2050650 | ok | remake review |
| game | 254700 | ok | original summary, not a review |
| insights | 2050650 | ok | remake report, not a review |
| review | 999999 | ok | unexpected ID, hold |
| review | missing | error | failure, hold |

The usable review sample is one original row and two remake rows, not seven reviews. Two rows are other output types and two require investigation. The counts above are illustrative only. If the analyst expected a separate edition or a particular add-on, verify its own catalog identity rather than assuming it has separate review data.

## Use with TubeText

[Steam Reviews input schema](https://apify.com/tubetext/steam-reviews-scraper/input-schema) supports store links, IDs and names; name inputs resolve to the initial search match. The [output schema](https://apify.com/tubetext/steam-reviews-scraper/output-schema) documents nullable `gameId`, `gameName`, `type`, and `status`. Use the confirmed IDs and keep the returned IDs in your dataset. A successful run alone does not establish that a name-only search chose the intended game. Check current pricing before collecting data. This is a static checklist, not a live test of the Actor, search ranking or review completeness.
