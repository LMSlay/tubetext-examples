# Why a new Google Play review is in Play Console but not in a public export

Being visible to the app owner and being public are different states. [Google Play says](https://support.google.com/googleplay/android-developer/answer/138230) new submissions are usually held for about 24 hours. The app owner can see and reply to a written review while it is held. During an investigation, the hold can last longer and abusive submissions can be removed. Do not treat 24 hours as a publication deadline.

| Fictional check | Safe conclusion |
| --- | --- |
| Monday 09:00: the owner sees a one-star written review marked not public; the public review snapshot does not contain it | The owner may handle the issue now. The public export does not yet have this review. |
| Tuesday 10:00: the row is still marked not public and Play Console shows a publishing pause | The normal delay is not an SLA. Do not call this a scraper failure or count it as a public written review. |
| The owner later sees it marked public, but the next capped export still lacks it | Check the exact app ID, country, language, sort and cap. The review might fall outside this sample. |

For your own app, record separately when you first saw the review in Console, its visible publication status, and when a public sample first contained it. If you did not observe publication, say “first seen in our sample,” not “published at.” For a competitor, you cannot see the owner-only status, so a missing row alone cannot tell you whether the review is delayed, removed, or outside your sample.

[TubeText App Reviews](https://apify.com/tubetext/google-play-reviews-ai/output-schema) exports supported public reviews. Keep the returned app-level `appRating` and `ratingsCount` apart from counts of public written rows in your sample. An unchanged displayed rating does not prove that no one submitted feedback. See also [handling edited reviews](google-play-review-edits-vs-new-review-count.md).

This is a static example. No app was accessed, reviews were posted, or Actor was run.
