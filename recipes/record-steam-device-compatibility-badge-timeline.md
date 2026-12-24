# Steam Deck badge changed after an update? Build a device-specific evidence timeline

A game's compatibility badge, a patch date and a player's experience are three different records. When somebody reports a regression after an update, a current storefront badge alone cannot tell you when the change occurred, which build Valve tested or why the rating changed.

This is a review-triage checklist for game developers and QA teams, not a compatibility test or a Steam certification service. Sources checked 2026-12-24.

## Keep these records separate

| Record | Minimum useful fields | What it establishes |
|---|---|---|
| Compatibility observation | App ID, device (Deck / Machine / other SteamOS), badge, visible reason if present, source link, observed UTC | What was visible at that time, not when the review was performed |
| Release event | App ID, branch, exact version/build if published, release UTC or original timezone, patch link | A published change, not the build installed by every player |
| Player report | App ID, report-created date, device, actual occurrence time if stated, runtime/version, build, settings or mods, symptom, source | A reported experience; individual details may be unknown |
| QA retest | Same app ID, device, build, runtime, default/nondefault configuration, steps and expected/observed result, test time | A controlled observation, not Valve's certification |

Use the original link and keep a separate field for later edits. If two badge observations differ, report a change **between** those observation times; do not invent an exact change timestamp. An inaccessible page has no recorded badge and is not the same as Valve's Unknown rating. Unknown means review not completed; Unsupported means a negative compatibility result.

[Valve's compatibility documentation](https://partner.steamgames.com/doc/steamhardware/compat) describes three hardware configurations, separate device ratings and possible automatic re-review after Proton changes, new test criteria or inaccurate reports. It also states a Deck Verified game is guaranteed Machine Verified under its criteria; that is not the reverse implication, nor proof every individual configuration will run. Its default performance criteria differ (Deck 30 fps at 800p; Machine 30 fps at 1080p).

## What real cases establish (and what they don't)

- [007 First Light, December 22 player discussion](https://www.reddit.com/r/SteamDeck/comments/1yr099q/007_first_light_has_lost_its_verified_status_on/): players report an apparent lost Deck badge and differing past/current performance. The publisher's [October 7 version 1.3.1 notes](https://ioi.dk/007firstlightgame/patch-notes/2026/1-3-1-game-update) document one of several updates. They do not establish which update caused the rating change.
- [Skyrim Special Edition, December 21 discussion](https://www.reddit.com/r/SteamDeck/comments/1yqh9hh/skyrim_has_lost_its_steam_deck_verified_badge/): players describe different keyboard/naming symptoms, including earlier working setups. A currently indexed store result indicates Unsupported; an exact historical transition or Valve test reason is not established here.
- [BioShock publisher announcements](https://steamcommunity.com/app/409710/announcements/): on December 16 the publisher explicitly announced Deck and Machine Verified for all three updated titles. Keep this dated announcement separate from the December 10 update and [player reports](https://www.reddit.com/r/SteamDeck/comments/1yhpxkn/the_bioshock_games_got_steam_deck_improvements_in/) of residual stutter or questions about save issues. The badge does not certify absence of every bug.
- [Against the Storm developer discussion](https://steamcommunity.com/app/1336490/discussions/0/569291508114686217/): in July a developer acknowledged a Machine Verified designation while saying the game had not been marked as having native controller support. Separate reports described Deck controls working, a different Machine/Bazzite setup failing, and later unresolved reports. Do not generalize the Bazzite report to standard SteamOS.
- [Eyes of the ElderWood developer discussion](https://steamcommunity.com/app/3963050/discussions/0/806847640195048343/): an install difficulty report on June 26 was followed by a user confirming installation with a different configuration on June 27, developer notice of default Proton availability July 6 and a dual Verified announcement August 20. Installation success is not the same as gameplay verification or the date of Valve's review.

These are public accounts and publisher statements, not measurements we performed.

## Worked example (invented data, not a real app)

| Date (UTC) | Record | Device | Result |
|---|---|---|---|
| Dec 1 | Store observation | Deck | Verified |
| Dec 5 | Publisher release | all | Build B published |
| Dec 6 | Player report | Deck | Launch failure; installed build unknown |
| Dec 7 | Player report | Machine | Launch succeeds with unspecified runtime |
| Dec 9 | Store observation | Deck | Unsupported |
| Dec 9 | Store observation | Machine | Verified |
| Dec 10 | QA note | Deck | Build B, default runtime, same launch steps: pass |
| Dec 11 | Store observation | Deck | inaccessible |

The two Deck observations bound the observed badge change to Dec 1–9. They do not prove whether build B or a different event triggered it. The Dec 10 controlled pass does not restore an official badge. The Machine observation cannot substitute for the Deck result. The inaccessible page on Dec 11 must stay missing. A later report posted after the release is not automatically from that release, and one successful test cannot disprove all prior reports.

## Use review exports for triage, not certification

[TubeText Steam Reviews Scraper](https://apify.com/tubetext/steam-reviews-scraper) accepts app IDs and supports review-date, language and recommendation filters. The [public output schema](https://apify.com/tubetext/steam-reviews-scraper/output-schema) includes `gameId`, `createdAt`, `text`, `language`, `recommended`, playtime at review/total and developer reply. The published schema does not establish a structured device identifier, installed build, runtime, review edit timestamp, current/historical compatibility badge, or device-specific telemetry. Keep this export separate from public official rating observations, patch notes and authorized internal QA records.

1. Choose equal-length pre/post release windows and consistent language, app ID, filter and sampling rules.
2. Keep only successful review rows. Preserve sampling limits and export time. Keep failures/unknowns separate from zero reported bugs.
3. Tag explicitly stated device and symptom as reported, not inferred telemetry. A Deck mention can be a comparison rather than actual testing. Leave ambiguous cases unclassified.
4. Inspect reports around the observed change interval. A review date does not necessarily match the incident date; playtime is not a device identifier.
5. Create a short reproduction queue with missing build, runtime and device information clearly visible. Confirm on authorized test hardware and request an official re-review through Steamworks if appropriate.

Do not calculate a device-specific failure rate from anonymous review text or promise every review or reported bug is covered. A denominator of all tests would require controlled execution or authorized telemetry. The optional summary can assist triage, but is not a reproduction log.

This static guide has not run an Actor or any game; no live export, device test, or certification was performed.
