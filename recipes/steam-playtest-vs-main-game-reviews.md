# Check the Steam app ID before comparing Playtest feedback with public reviews

A **Request Access** button on a game's Steam page isn't evidence that the Playtest and full game share review data. [Valve’s Steam Playtest documentation](https://partner.steamgames.com/doc/features/playtest) explains that Playtest uses a separate child app ID even though sign-up can appear on the main game page. A tester who only joined that Playtest cannot review the main game on that basis.

## Fictional example: one studio, two app IDs

- Main game app ID: 910001. Your authorized collection of its public reviews yields 32 review rows.
- Playtest app ID: 910002. The studio reports 100 private survey responses from testers.

Report these as **32 public main-game review rows** and **100 survey responses**, not 132 Steam reviews. A public reviews export doesn't include the private survey. If someone later obtains the main game and leaves a public review, count the review under the main app ID and don't infer who also filled out a survey.

Before comparing sentiment across releases, record the app ID, dates, filter settings and how many rows you collected. If a public export is empty, check the ID, access and sample settings before concluding there was no feedback.

For public reviews from the main game's app ID, see [Steam Reviews Scraper + AI Insights](https://apify.com/tubetext/steam-reviews-scraper) and [how to deduplicate recent and helpful samples](steam-review-dedup-helpful-recent.md). Fictional IDs and counts; no Steam or Actor run was performed.
