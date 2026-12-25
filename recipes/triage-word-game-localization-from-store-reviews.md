# Triage word-game localization from app store reviews

A low-star rating in a particular storefront is a useful investigation trigger, not a diagnosis of why someone disliked the game. Translating the storefront description and translating the playable levels are separate jobs.

A [December 2026 indie developer discussion](https://www.reddit.com/r/IndieDev/comments/1yp6b8g/do_you_publish_in_other_languages_i_got_a_few/) describes a small set of very low ratings associated with non-English-speaking markets. The developer suspected an English-language word puzzle could be difficult for other players, but acknowledged other possible causes. No review-level causal explanation or successful post-localization outcome is verified.

## Separate the evidence

1. **Storefront:** Record the app identifier, platform, requested market, language selector where applicable, date window, sorting, rating filter and observation time. Apple's [ratings and reviews documentation](https://developer.apple.com/help/app-store-connect/monitor-ratings-and-reviews/view-ratings-and-reviews/) describes country/region and version filtering. The selected storefront does not prove a reviewer's nationality, location, preferred language or installed app locale.
2. **Review:** Read the original review text, preserve rating and version if present, and flag missing values. A star-only rating supplies no text evidence for the reason. Keep only directly evidenced complaints in a definite category.
3. **Store listing:** Inspect the actual language claims, screenshots and metadata in that market. [Apple's localization information](https://developer.apple.com/help/app-store-connect/reference/app-information/app-store-localizations/) describes the storefront's localization choices. A translated store description does not prove the shipped game supports that language.
4. **Game behavior:** Inspect menus separately from the actual puzzle dictionary, clues, answer validation, level generation, text layout and accessibility. In a word game, translating a clue and answer does not guarantee that letter constraints still work. For example, the English anagrams STOP and POTS share letters; translating those words separately need not preserve the relationship. [Android localization guidance](https://developer.android.com/guide/topics/resources/localization) distinguishes resources from functional behavior.

## Fictional review triage

These are invented rows from a fictional version 1.2. No real reviews or live runs are represented.

| Requested market / language | Stars | Review text | Evidence category |
|---|---:|---|---|
| US / en | 4 | Fun levels. | No localized defect reported |
| FR / en | 1 | I can read the French menus, but all the puzzles require English words. | Explicit puzzle-language complaint |
| FR / fr | 1 | The game closes when I tap Start. | Explicit crash complaint |
| FR / fr | 1 | — | Reason unknown |

In the three fictional low-star observations, one contains direct puzzle-language evidence, one reports a crash, and one has no reason. That is an illustration of evidence classification, **not** a population rate, a statement about French users or a forecast of sales. A duplicate review seen in two filtered requests is not two verified independent people. If you cannot reliably deduplicate, leave the combined unique count unknown.

## Turn language complaints into a focused test

- Choose one language with an explicitly reported mismatch; verify the described version before assuming it affects today's release.
- Build a small set of representative localized puzzles. Ask native-language reviewers to try them before seeing the expected solution; record valid alternative answers rejected, invalid answers accepted, and unplayable clues.
- Check store claims, initial language choice, UI layout, clues, answer sets and fallback behavior independently.
- Do not attribute crash or performance complaints to language without reproducing that relationship. Compare the same market, version and observation window after a release, using authorized denominators when a real conversion metric is needed.

## Where TubeText fits

The [TubeText App Reviews API](https://apify.com/tubetext/google-play-reviews-ai/input-schema) accepts Google Play and App Store identifiers or links. The documented country selector applies to both stores, but the country in an App Store URL overrides it, and the language selector applies to Google Play only. Apple feed depth is bounded. The [output schema](https://apify.com/tubetext/google-play-reviews-ai/output-schema) includes text, rating, date and optional app version, but it does not document a review ID, country or language on each row. Record request metadata outside the result and keep samples separate if unique identity cannot be established. Use actual review text for evidence; summary or AI report alone is not a verified diagnosis.

The product provides public review evidence, not private developer conversion analytics, user-language identity, shipped-level validation, installed version verification, native QA or evidence that localization will increase revenue. This is a static guide; no Actor run or app test was performed.
