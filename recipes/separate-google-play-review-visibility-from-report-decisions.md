# Separate Google Play review visibility from report decisions

A [developer's December 2026 discussion](https://www.reddit.com/r/googleplayconsole/comments/1yg8wio/apparently_having_no_ads_makes_your_game_a_scam/) describes an unfavorable review the developer believed was misleading. The developer reported it and later said Google declined to remove it. That establishes the reported outcome, not independent proof of the review's claims, the application's behavior or Google's reasoning.

[Google Play's reporting guidance](https://support.google.com/googleplay/android-developer/answer/7318385?hl=en) explains that removal requests are assessed against the comment policy. A rejected request cannot be submitted again for that same review. Negative sentiment or disagreement is not by itself evidence of a policy violation. Do not automate flags, repeated reports, suppression or rating manipulation.

## Record three independent observations

* **Public text visibility:** keep app/package, requested country/language, sort, cap, collection date and observed text/rating. A missing row in a bounded scrape is not proof of a removal. A collection error is not a successful empty result.
* **Owner-side state:** only for an app whose owner has authorized access, retain the exact store review identifier, source timestamp and public/unpublished status when available. Google says [new reviews normally have a publication delay](https://support.google.com/googleplay/android-developer/answer/138230?hl=en), and investigations may delay publication further. An owner-visible item can therefore be absent from the public listing without having been deleted.
* **Report decision:** keep an authorized platform decision separately, with the same review ID and decision time. Do not infer accepted or rejected status from public visibility, sentiment or an AI topic report. Keep review text and rating count separately; a changed aggregate rating is not proof that one particular review was removed.

The owner-side [review API](https://developers.google.com/android-publisher/api-ref/rest/v3/reviews) offers identifiers and fields that public samples may not expose. The reporting decision may require separate authorized owner-console evidence; it is not assumed to be part of that API. Do not link users by display name, rating or similar text when a stable ID cannot be established.

## Synthetic acceptance fixture

| Case | Public snapshot | Authorized owner evidence | Conclusion |
| --- | --- | --- | --- |
| A | No row | New review, not yet public | Publication pending; not removed |
| B | Previously visible, absent from current top-N | None | Not observed; reason unknown |
| C | Still visible | Same review ID, report rejected | Rejected, do not resubmit |
| D | Absent | Same review ID, explicit policy-removal decision | Decision confirmed for that review; aggregate effect unknown |
| E | No rows returned, collection error | None | Collection failed; visibility unknown |
| F | Aggregate rating count changed | No matching review identity or decision | Aggregate change observed, cause unknown |

These are invented examples, not a platform moderation test. In case C, keep the rejected outcome even if the review subsequently disappears; public visibility is a separate time series. In D, authority to identify one removed review does not establish the fate of other reviews or explain the store-wide rating.

For ratings that have only recently appeared, also avoid claiming a universal publication threshold from one developer's timing. [Google Play distinguishes recent-weighted public ratings and lifetime measures](https://support.google.com/googleplay/android-developer/answer/138230?hl=en); those measures and the written-review sample need not agree.

## Where TubeText fits

[TubeText App Reviews](https://apify.com/tubetext/google-play-reviews-ai) supports bounded public Google Play feedback exports with review text, ratings, dates, available version information and developer replies. The [input schema](https://apify.com/tubetext/google-play-reviews-ai/input-schema) includes sort, country, language, date and result limits. Its `onlyNew` mode is intended for new-review delivery and may stop on a previously delivered review; it is not a full visibility or revision audit. Use comparable authorized snapshots where the task needs visibility changes. Preserve inputs and observation time independently.

The [output schema](https://apify.com/tubetext/google-play-reviews-ai/output-schema) does not document stable review IDs or report judgments and does not replace Play Console. Keep the review theme, independently reproduced app issue and policy decision distinct. AI insights can help triage a bounded sample; they do not certify a violation, prove fraud, count all affected users, or justify removal. Consult the live pricing page for fees. This guide is a static evidence-handling checklist, not a live run, account inspection or moderation action.
