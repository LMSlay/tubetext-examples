# Triage Steam localization feedback without guessing the game language

A Steam review written in Portuguese can describe a game played in English. A screenshot of Portuguese subtitles does not establish that the menus or voice audio are Portuguese. [Valve's review API](https://partner.steamgames.com/doc/store/getreviews) exposes review language. [Steamworks localization](https://partner.steamgames.com/doc/store/localization) distinguishes the store page from in-game localization.

## File the smallest issue you can reproduce

1. Keep the original review text, identifier where available, review language, and observation date. Mark any analyst translation as a translation.
2. Record the affected surface: store description, game UI, subtitles, audio, or input behavior. Keep the exact string and the in-game language only if evidenced. Record build/branch separately; never derive either from the review date or locale.
3. Try the same action in the reported locale and a control locale on the same build, with the same settings and input. If neither reproduces, keep it as reported. If only one fails, describe the locale-specific symptom. If both fail, don't assign it to localization just because it was reported in another language.
4. Record what the patch notes claim separately from what QA reproduced after patching. Compare rendered UI or actual audio, not just the translation file.

| Fictional report | Handoff |
| --- | --- |
| Portuguese review says “the quest button does nothing” and supplies neither a screenshot nor a locale. | Review language Portuguese; in-game locale unknown; route to functional triage. |
| Chinese tutorial says paste a command delimiter. The full-width delimiter fails only on the reported build. | Keep the exact character and input method; reproduce and route to the responsible input/UI owner, not necessarily translation. |
| Polish subtitle remains English in one scene, but Polish menus work. | File a subtitle issue for that scene and build, not missing Polish support everywhere. |

[TubeText Steam Reviews](https://apify.com/tubetext/steam-reviews-scraper) documents public review rows, a review-language filter and optional English summaries. Keep the originating row for each claim; an English summary is not the player's game language. A review export is monitoring input, not a QA run or an estimate of country-level demand. The examples above are fictional and no Actor was run.
