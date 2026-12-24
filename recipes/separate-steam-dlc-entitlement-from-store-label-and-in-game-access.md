# Separate Steam DLC entitlement from the store label and in-game access

A DLC launch complaint may have several distinct causes: an offer does not include the expected item, the account lacks the appropriate license, the content has not been installed, the base game fails to start, or the content is actually inaccessible in-game. Store labels, public reviews and paid access are different evidence.

On December 14 a [Frostpunk 2 discussion](https://www.reddit.com/r/Frostpunk/comments/1ykv5l6/the_edition_does_not_include_the_new_dlc_also_the/) reported that Deluxe Edition ownership appeared to conflict with the new expansion's purchase prompt. One participant reported the game would not start even after checking files; another reported being able to play the expansion despite a conflicting store label. These are self-reported experiences, not verified causes, account records or a measured rate of defects.

The official [Frostpunk 2 DLC list](https://store.steampowered.com/dlc/1601580?l=english) identifies The Surge (released December 14) and describes the Deluxe upgrade's included future DLC. The [base game](https://store.steampowered.com/app/1601580/), [upgrade](https://store.steampowered.com/app/4065430/) and [expansion](https://store.steampowered.com/app/4124760/) are different product identifiers. The [Steam announcements](https://steamcommunity.com/app/1601580/allnews/?l=english) provide dated patch context, but a patch addressing another DLC launch problem does not establish that this specific entitlement complaint was resolved. Keep platform and version scope when checking fixes.

## Four evidence layers

1. **Catalog and purchase scope:** record the exact base app ID, DLC app ID, offer or package, platform and dated terms. A bundle's public description is not proof of an individual account's license. Do not tell customers to buy an item again based on a public store label.
2. **Authorization:** for your own authorized QA accounts or customer cases with permission, check current ownership of the precise DLC through the appropriate official Steam account or developer interface. Do not expose any account identifiers, credentials or purchase records publicly.
3. **Content delivery:** verify applicable installation, build, DLC selection and availability. [Steamworks' DLC documentation](https://partner.steamgames.com/doc/store/application/dlc) explains that content may be distributed within the base game files and unlocked for eligible owners, or downloaded separately. A local file's presence alone therefore does not prove a license; a valid entitlement does not prove installation.
4. **Functional access:** launch the matching base-game build and test a specific DLC feature with an authorized test account. If the game will not launch, record the blocked access test; do not automatically classify the cause as licensing. Retest the same scenario after a relevant update before recording a fix.

## Synthetic QA matrix

| Case | Store display | Authorized DLC license evidence | Installation/launch/access | Classification |
|---|---|---|---|---|
| A | Buy | Unknown | Base launches; expansion feature works | Label/access discrepancy; license unknown |
| B | Owned | Confirmed | Content delivery incomplete | Delivery incomplete |
| C | Owned | Confirmed | Base fails to launch; DLC test not run | Launch blocker, no DLC-access verdict |
| D | Buy | Unknown | Public review says Deluxe; no test | Entitlement unknown |
| E | Unknown | Only base game's review purchase flag | Not tested | Entitlement unknown for the expansion |
| F | Owned | Confirmed | Matched build launches; DLC feature works | Access verified for the test scope |
| G | Owned | Confirmed | Base launches; intended feature inaccessible | Unresolved; investigate configuration/build |

Use one row per product and account test scope with a timestamp. Keep the package promise, reported store label, actual entitlement, installation and feature result as separate fields. Never merge all product IDs or infer a confirmed payment/refund from a review or another player's outcome.

## What review analysis can provide

The [TubeText Steam review output schema](https://apify.com/tubetext/steam-reviews-scraper/output-schema) includes the reviewed application's ID, review text, review date, recommendation, playtime when available, purchase-origin and free-copy flags, and optional game-level summaries. Tag narrative evidence as a reported symptom (for example, purchase display, content delivery, launch or in-game access). A purchase flag for a base-game review does not establish ownership or payment for the expansion, and the schema does not contain individual licenses, purchase receipts, build/depot installation state or tested feature access. Verify each confirmed incident separately using authorized internal data rather than linking public reviewers to private accounts.

This is a static checklist with synthetic states. No Steam account was checked, no game or DLC was purchased, no refund was initiated and no Actor or live QA test ran.
