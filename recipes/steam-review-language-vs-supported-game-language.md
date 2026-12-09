# Separate Steam review language from game language support

A French review shows that a review was recorded under French. It doesn't tell you whether the game has a French menu, subtitles, or voice track. A translated Steam store description doesn't establish those features either.

[Steamworks localization documentation](https://partner.steamgames.com/doc/store/localization) treats store-page localization and in-game support separately. The game's language table can show different values for Interface, Full Audio, and Subtitles. [Steam's review reference](https://partner.steamgames.com/doc/webapi/IUserReviewsService) uses review-language selections to choose review rows, separately from the language of the score label. Steam also [lists game-support-only languages](https://partner.steamgames.com/doc/store/localization/languages) that can appear on a game's store page without being supported by Steamworks APIs. Don't turn an unsupported API selector into zero reviews.

## Paper example: “No French voices”

Suppose the store table for the app checked today says French Interface: yes, Subtitles: yes, Full Audio: not listed. A French review says “No French voices,” and an English review also asks for French dubbing.

- Keep the original review language and the requested feature as separate fields. Both example reviews concern French voice, despite different review languages.
- Record what the store actually lists in each column, using the app ID and the check date. “Not listed” is a store observation. It doesn't establish what was available when the review was written.
- Count verified mentions in a known sample, not language demand across all players. Preserve mixed-language text, quoted complaints and uncertain requests for a human check. Mark a translation separately from the original.

When comparing pre- and post-update feedback, distinguish a review date from the version the player explicitly says they used. If you don't know whether a patch changed localization, report that gap without reconstructing support from the reviews.

This is a fictional example, not a live Steam export or a test of [TubeText's Steam review Actor](https://apify.com/tubetext/steam-reviews-scraper). See also [review language versus developer replies](steam-review-language-vs-developer-reply.md).
