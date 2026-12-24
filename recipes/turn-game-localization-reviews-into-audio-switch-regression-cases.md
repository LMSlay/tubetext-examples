# Turn game localization reviews into audio-switch regression cases

A review written in English can report a Chinese audio option or Japanese subtitles. The review language is not proof of the player's runtime preferences, and a developer announcement that removes a problematic dub is not proof that independent audio selection now works.

A real example: [Heroes' Vow: Three Kingdoms, AppID 3020510](https://steamcommunity.com/app/3020510/) announced Japanese, Korean and English officer voice-overs in v1.1.0 on December 3, 2026. A [December 3 player review](https://steamcommunity.com/app/3020510/negativereviews/?browsefilter=mostrecent&filterLanguage=english) complained about the new English voice quality and inability to return to the prior Chinese voices. The player updated the review to acknowledge removal of the English voiceover in v1.1.1 and planned further evaluation. The official December 4 log says the English voiceover was temporarily withdrawn for rework. Neither source confirms that a separate voice-language selector was implemented. The displayed current playtime is not the amount played when the original review was posted.

## Keep the language dimensions independent

[TubeText Steam Reviews Scraper](https://apify.com/tubetext/steam-reviews-scraper) documents game ID, review text, review language, creation time, recommendation, review-time playtime, total playtime and developer response in its [output schema](https://apify.com/tubetext/steam-reviews-scraper/output-schema). Those fields guide investigation; they do not document the installed build, runtime language settings, exact changed subtitle line, installed audio assets or executed QA outcomes.

Steam's [localization documentation](https://partner.steamgames.com/doc/store/localization) distinguishes game localization from translated store content and cautions against treating language as geography. Its [store/build review process](https://partner.steamgames.com/doc/store/review_process#languages) checks interface, full audio and subtitles separately. This is a check of declared support, not a promise every combination of languages can be selected independently.

For each observed review, preserve the source AppID and link if available, filter, raw review text and observed date; also preserve the declared review language and actual written language (if confidently identifiable) independently. The English-filtered review page above can display other-language text; do not treat the filter as a guarantee of the text's language. Do not infer the player's location.

Create a separate triage record: intended spoken language, observed spoken language, interface language, subtitle language, reported build, reproduction route and complaint class. Only set fields from explicit evidence. Voice quality, missing selection control, unexpected fallback, subtitle translation quality and missing UI labels are separate defects or requests. A native review identifier/update timestamp, where available via an authorized source, can assist with tracking; do not assume TubeText's current public schema supplies them.

## Fictional triage

| Review evidence | Classification | QA question |
| --- | --- | --- |
| English text: wanted Chinese voice, English forced; no selector | audio-switch unavailable / reported mismatch | Is independent audio selection intended and available? |
| Chinese text with English review label: subtitle wording wrong | subtitle translation quality | Can a native-language reviewer reproduce the exact line? |
| Japanese text: English dub sounds unnatural | voice quality | Check the relevant audio asset; selection state unknown. |
| English text: menu labels untranslated | UI localization | Reproduce under explicit UI locale. |
| Chinese text: asks for Spanish support | feature request | Check current advertised support; not automatically a defect. |
| English text: "language is broken" | unclear target | Ask for exact screen or scene, not an assumed audio bug. |

Recommendation polarity is separate from complaint class. Positive reviews can contain actionable requests. A single review can mention multiple defects; one review is not multiple affected players.

## Independent audio selection regression

If the product specification supports independent language settings, create an authorized test case against the exact build and entitlement. Record expected and actual UI, subtitle and audio locales for:

1. Fresh launch with the initial documented defaults.
2. Change audio while leaving UI and subtitle choices unchanged.
3. Load a save and restart to check persistence.
4. Try only advertised, supported combinations; when an audio locale is temporarily withdrawn, verify the expected fallback or unavailable indication and updated support messaging, not the presence of the withdrawn asset.
5. Verify representative dialogue/scene and menus. A control label alone does not confirm what played.

Record PASS only for an executed case where all expected outcomes match, FAIL if an observed outcome conflicts; otherwise UNTESTED/UNKNOWN. A patch announcement, review edit or AI inference is not an executed case. Do not claim churn or localization-wide defect rate from bounded review samples.

This recipe uses fictional examples, no game install, paid Actor, or live QA execution. See [Actor pricing](https://apify.com/tubetext/steam-reviews-scraper/pricing) before using the discovery tool.
