# Compare the Steam Deck badge with feedback from Deck players

Steam's compatibility badge tells you what Valve found when testing a game for a device. Reviews tell you what some players reported. Keep the two separate: a Verified game can have complaints, and positive reviews do not turn an Unknown badge into Verified.

[Steamworks' compatibility reference](https://partner.steamgames.com/doc/steamhardware/compat) describes Verified, Playable, Unsupported, and Unknown. It also says that Steam Deck and Steam Machine compatibility ratings are independent. Check the specific device and note the date you saw the badge; don't copy a Steam Machine result into the Deck column.

| Fictional evidence | What to record |
| --- | --- |
| Deck Verified; two recent reviews mention small menus | Record the badge and review observations separately. Check the reported resolution, game version and steps before calling it a regression. |
| Deck Unknown, Machine Verified; nine positive reviews explicitly mention playing on Deck | Keep Deck Unknown. The positive sample is useful context, not Valve's compatibility result. |
| Native review has `primarily_steam_deck: true` but does not describe a device-specific issue | Keep it in the appropriate review cohort, but don't attribute the issue to Deck without evidence. |
| Review export lacks a device flag or a clear device mention | Mark the review's device unknown. A missing flag is not proof of desktop play. |

[Steamworks' user-reviews documentation](https://partner.steamgames.com/doc/webAPI/IUserReviewsService) describes a native filter for reviewers who had played more than half their time on Deck when they wrote the review. That is not a current hardware test or a count of all Deck players. When checking complaints, record how you selected reviews, the dates, filters, and sample size. Don't extrapolate complaint frequency to every owner.

For general public review text and dates, see [TubeText Steam Reviews](https://apify.com/tubetext/steam-reviews-scraper) and its [output schema](https://apify.com/tubetext/steam-reviews-scraper/output-schema). Confirm that a field exists in your actual export before using it; the native cohort filter and badge are not assumed to be part of this Actor's output. If you only have text, explicitly reported device mentions are a separate manual sample. Examples are synthetic; no hardware tests or Actor runs were performed.
