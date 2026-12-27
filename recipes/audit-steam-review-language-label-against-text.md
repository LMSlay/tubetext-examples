# Audit Steam review language labels against the actual text

If an English review is filed under Dutch, an English-only review export may miss it. [A March 2025 Steam user report](https://www.reddit.com/r/Steam/comments/1jlr7jh/) described this exact mismatch, and [a later multilingual user report](https://www.reddit.com/r/Steam/comments/1uu9eqi/) reported difficulty selecting the review language while writing. These are user observations, not proof that every review is mislabeled or that Steam uses any particular detection algorithm.

## Keep two language columns

- **Platform label:** preserve the returned `language` unchanged. [Steamworks GetAppReviews](https://partner.steamgames.com/doc/webapi/IUserReviewsService) documents a review-language selector and the separate review body. The score's `display_language` is a different setting.
- **Text assessment:** classify the original body as a particular language, mixed, or uncertain. A single word, emoji, game name or code is not enough for a confident label. Save the assessment method and any translations separately.
- **Comparison scope:** when the question is about the words players actually wrote, start with a bounded all-language sample, not a single language. Choose the same app ID, date range, purchase scope, review type, sort, and cap across repeats. Record any platform exclusion or incomplete collection. Avoid treating absence from a narrow export as absence from Steam.

### A fictional six-row sample

| Row | Platform label | Original text (invented) | Text assessment | Recommended |
| --- | --- | --- | --- | --- |
| A | English | The tutorial works well. | English | Yes |
| B | Dutch | The game crashes at startup. | English | No |
| C | German | Der Start dauert zu lange. | German | No |
| D | English | Super! | Uncertain | Yes |
| E | Dutch | Een mooi spel, but the menus freeze. | Mixed | No |
| F | German | Everything runs smoothly now. | English | Yes |

The platform English subset has 2 rows, both positive. The confident English-body subset has 3 rows, 2 positive, including B and F that the English label filter would miss. One mixed and one uncertain row remain separate. The two positive shares are 2/2 = 100% and 2/3 ≈ 66.7%; neither is a Steam-wide score. Of the 4 confidently single-language rows, 2 disagree with the platform label (50%). Report the denominator and the two unclassified rows; do not extrapolate this intentionally small sample to all reviews.

## Using a bounded export

[TubeText Steam Reviews](https://apify.com/tubetext/steam-reviews-scraper/input-schema) documents `language=all` as an option (the default is English), a per-game result cap and a date window. Its [output schema](https://apify.com/tubetext/steam-reviews-scraper/output-schema) includes `type`, `status`, `text`, `language` and `recommended`. Work only with successful review rows, not game summaries or AI insights. Keep raw text unchanged; add your own analyst columns after export, and retain the run ID plus a local row reference or a verified review identifier. The English AI report is not a language classifier and cannot replace original rows. Use a small sample first; [check current pricing](https://apify.com/tubetext/steam-reviews-scraper/pricing) before running.

This audit does not change Steam's public review score, repair its UI, infer the reviewer's country, or identify the language they used in-game. For localization triage see [this distinction](steam-review-language-vs-supported-game-language.md). TubeText Labs maintains the linked Actor. The rows and arithmetic are a static example; no live review export or Actor was run.
