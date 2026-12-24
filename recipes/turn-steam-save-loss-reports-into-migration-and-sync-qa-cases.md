# Turn Steam save-loss reports into migration and sync QA cases

A review saying that a game "lost my save" does not identify the failing stage. A save might still exist but be read from another location or another runtime; a local migration might succeed without transferring the latest revision between devices.

In late November 2026, the developer of [over the hill announced a save-data migration](https://steamcommunity.com/games/2929250/announcements/detail/708914968608638390). A player [described current progress on their PC but older progress on Steam Deck](https://www.reddit.com/r/overthehillgame/comments/1y6xnxj/hey_guys_my_game_desincronized_from_the_steam/), with local manual migration insufficient to establish subsequent sync. A [separate discussion](https://www.reddit.com/r/overthehillgame/comments/1y8a2xf/progress_reset_on_steam_machine_but_ok_steam_deck/) reported different progress on two devices despite a current cloud status. A December 1 update attributed the issue to native Linux sync, and a player confirmed restored sync. That is evidence of a particular reported resolution, not a verified fix for every player.

[Steam's Cloud documentation](https://partner.steamgames.com/doc/features/cloud) distinguishes session-end synchronization, cross-platform locations, platform overrides, and dynamic synchronization for supported applications during suspension. Keep those stages separate in a defect hypothesis.

## Extract a bounded review sample

Use review texts to build a QA queue, not to infer loss of files or estimate all-player incidence. For each relevant review, record the app ID, observed date, stated platform/runtime, stated build, last known progress, action sequence, expected progress and observed outcome. If a reviewer mentions neither a version nor runtime, mark them unknown. Player hours are not hours of lost progress.

Use the following fictional reports to build isolated tests with disposable development saves, never real player saves.

| Fictional report | Candidate test family |
| --- | --- |
| After updating, the same PC starts at the tutorial. | Local save migration or load |
| PC shows checkpoint 7; Deck loads checkpoint 5 after exiting PC. | Download, sync or cross-platform path |
| Deck loads checkpoint 7 but PC remains at 5 after Deck exits. | Upload, sync or path on return |
| Proton loads progress; native Linux starts fresh. | Runtime-specific save location/mapping |
| Suspending Deck then playing on PC makes prior progress reappear on wake. | Suspend/resume and dynamic sync, where supported |
| "Everything gone" with no sequence. | Unclassified; request context |

For a regression case, use distinct fixture revisions (for example, checkpoints 5, 7 and 8) and record what the game actually loads at every stage. Preserve backup copies before any migration or overwrite experiment. A local migration pass, cloud-status icon or successful upload does not establish a round-trip pass. A patch note is a separate evidence record; close only the specific case independently verified on the target runtime/build.

[TubeText's Steam reviews export](https://apify.com/tubetext/steam-reviews-scraper/output-schema) includes optional game ID, language, review text, creation date, recommendation, hours at review and developer response. It does not document native save-file access, a verified runtime/build for every review, or sync logs. Use appropriate authorized developer test environments for validation; review samples only help prioritize which cases to test.

This is a static example, not a game execution, access to players' saves, a confirmed defect rate, or a live Actor run.
