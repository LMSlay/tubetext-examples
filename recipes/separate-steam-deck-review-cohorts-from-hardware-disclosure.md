# Steam Deck review cohorts are not the same as disclosed hardware

After a game update, a developer may want to know whether reviewers who mostly play on Steam Deck are reporting different problems from other reviewers. A missing hardware attachment is not evidence that the reviewer played on a desktop.

[Valve's current reviews API documentation](https://partner.steamgames.com/doc/webAPI/IUserReviewsService) distinguishes a majority-Deck playtime filter, Deck playtime when a review was submitted, and optional author-shared hardware. In [a Steam client issue](https://github.com/ValveSoftware/steam-for-linux/issues/12965), authors reported missing or inconsistently displayed hardware attachments even after attempting to share them. The issue is not evidence of a problem with any particular third-party scraper.

## Keep three signals distinct

- **Native Deck cohort:** the platform's explicit `primarily_steam_deck` classification, when available. Valve defines the filter using more than half of the author's playtime at review time.
- **Shared hardware:** the reported device details, if the author chose to display them and they were obtained.
- **Text claim:** what the player says about the device used, which may be useful for triage but is not a verified hardware record.

This imaginary dataset illustrates the separation. It is not an Actor response.

| Review | Native Deck majority | Shared hardware | Text evidence | Cohort |
|---|---|---|---|---|
| A | true | missing | mentions crashes | Deck majority |
| B | false | GPU reported | mentions Deck | Not Deck majority |
| C | missing | missing | mentions Deck | Unknown |
| D | missing | CPU reported | no device claim | Unknown |

In this example, one of two known native classifications is Deck-majority; two of four rows are unknown. Counting all missing rows as non-Deck would change the denominator and falsely make the Deck share 25%. The 50% share is only among rows with a known cohort, not the fraction of all players or devices.

If the team has reliable total and Deck playtime measured at the review timestamp, it can retain both for inspection. Do not compare today's lifetime playtime against the review-time Deck value. If the native cohort is not supplied, do not synthesize a verified flag from a hardware label or text mention.

## Apply to a patch review

[TubeText Steam Reviews Scraper](https://apify.com/tubetext/steam-reviews-scraper) documents game review text, recommendation, playtime, timestamps and developer replies. A native Deck-only filter or the full hardware taxonomy is not documented in its public input schema. For an existing export that lacks those fields, keep a separate text-based triage column and leave hardware/cohort unknown unless another authorized source supplies it for that same review ID.

Compare the same app, review date window and sampling rules; report known and unknown coverage alongside complaint counts. To prioritize a bug, reproduce it on the relevant supported build and device. Review counts alone do not establish hardware-wide failure rates or patch causality.

This is a static integration checklist, not a live API call or a guarantee of Deck or hardware data. Check the current product documentation and pricing before running.
