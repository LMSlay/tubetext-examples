# Steam review language is not developer reply language

When you audit a localized Steam release, track three things separately: the language of the player's review, the language of your developer reply, and the language Steam uses for its review-score label.

| Field | What to use it for |
| --- | --- |
| `languages` in Valve's request | Choose which review languages to include. The [Steamworks documentation](https://partner.steamgames.com/doc/webapi/IUserReviewsService) says an empty list defaults to English and `all` requests every language. |
| `display_language` | Localize the returned score description. It does not translate reviews or select the language of replies. |
| `language` on a review | Label the language Steam attributes to the review. It is not the player's country or their in-game language. |
| `developer_response` | Inspect the reply text separately. Valve documents the reply and its timestamp, but not a dedicated reply-language field. Mark unclear or mixed replies as such. |

**Fictional patch triage:** a Spanish review says the tutorial still freezes and the developer replies in English, “Fixed in 1.2.1.” Count this as one Spanish review and one English reply. Do not count it as a confirmed fix without a reproduction check or player confirmation. Changing the score label to French does not make either text French.

For repeat exports, save the app ID, language parameters, time window, and purchase and off-topic filters. Keep translations or AI summaries in separate columns so the original wording survives. If you want to audit **new replies to old reviews**, compare snapshots of those review IDs; [a new-review-only run](steam-review-edits-vs-new-reviews.md) is not the same as tracking new replies.

[TubeText Steam Reviews Scraper](https://apify.com/tubetext/steam-reviews-scraper/output-schema) documents review language and developer reply text. Check the export for the actual fields you need. If your audit needs reply timestamps, don't assume the same fields are available in every export; check Valve's documented response. Any optional AI report is a separate artifact. [Check pricing](https://apify.com/tubetext/steam-reviews-scraper/pricing) before an export.

TubeText Labs maintains the linked Actor. The example is fictional; no game reviews or Actor run were tested for this guide.
