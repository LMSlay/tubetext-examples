# Separate Steam DLC reviews from base-game reviews mentioning the DLC

When researching an expansion launch, you may need both the reviews written on the expansion's own store page and the reviews of the base game that mention it. They answer different questions. A user [reported difficulty browsing DLC reviews](https://steamcommunity.com/groups/SteamClientBeta/discussions/0/600768722043428724/) in January 2025; that is historical user feedback, not confirmation of a current Steam-wide bug.

## Define two scopes

* **Direct reviews:** reviews whose reviewed application is the exact DLC app ID.
* **Base-game mentions:** reviews whose reviewed application is the base game's app ID and whose text has been checked for a reference to that particular DLC.

[Steamworks DLC documentation](https://partner.steamgames.com/doc/store/application/dlc) explains that each DLC is assigned its own application ID. The official [GetAppReviews reference](https://partner.steamgames.com/doc/webapi/IUserReviewsService#GetAppReviews) scopes results by application and exposes review filters, pagination and matching totals. A small visible list is not by itself proof that other reviews are missing or removed. Record the same language, purchase-origin, date and moderation-filter settings when comparing counts. A limited export remains a sample.

Search for the exact expansion name and known aliases in the base game's returned text; manually confirm ambiguous hits. Keep direct DLC rows even if the writer does not name the DLC in the text. Do not copy the base-game overall recommendation into the DLC's direct review score.

## Static worksheet

Assume a fictional base game B and expansion D, with the following already collected review rows. IDs are fictional.

| Reviewed app | Review ID | Recommendation | Text classification |
| --- | --- | --- | --- |
| B | b1 | Negative | Confirmed D mention |
| B | b2 | Positive | No D mention |
| B | b3 | Positive | Ambiguous abbreviation; hold |
| B | b4 | Positive | Confirmed D mention |
| D | d1 | Negative | No name in text |
| D | d2 | Positive | Names D |
| D | d2 | Positive | Repeated page row |
| unknown | x1 | Negative | Claims D, app not verified |

After deduplicating by app and review ID, D has two direct review rows, one positive and one negative. B has two confirmed D mentions, one positive and one negative. The unrelated base review is not D feedback; ambiguous and unknown-app rows remain unresolved. Do not combine the two sets to report a single DLC score: even if both sets are 50% positive in this tiny fixture, their denominators and reviewer intent differ.

If a direct export returns only part of the platform's matching total, report the unique rows returned and the matching total separately, along with the filter and retrieval time. If the export has no trustworthy matching total, coverage is unknown. A missing DLC app ID is not evidence of zero reviews.

## Where TubeText fits

The [TubeText Steam Reviews Scraper input](https://apify.com/tubetext/steam-reviews-scraper/input-schema) accepts game links, app IDs and game-name searches; the first name match may not be the intended title. Its [output schema](https://apify.com/tubetext/steam-reviews-scraper/output-schema) supplies the reviewed application ID, review information and optional AI insights. Use the exact intended app ID and verify returned scope before analysis. The public description does not establish that the Actor retrieves every DLC's complete review history; verify coverage separately before buying a larger export. Public review data does not prove DLC ownership, installation, sales, or refund totals.

This worksheet uses invented rows, not Steam or Actor output. No account was accessed, query executed, or purchase made. TubeText Labs maintains the linked Actor.
