# Separate Google Play testing feedback from public reviews

A Play Console testing note and a review visible on the Google Play store are different evidence. [Google's Play Console help](https://support.google.com/googleplay/android-developer/answer/138230?hl=en) describes separate views for production reviews and testing feedback, and says beta feedback is not publicly visible on Google Play.

## Fictional example: the same crash during two phases of a release

An owner has 6 testing notes reporting a sign-in crash. A later public sample contains 80 written reviews, of which 4 mention a sign-in crash. Report “6 testing notes” and “4 of 80 sampled public reviews” separately. Neither count establishes how many unique users encountered the crash. A closed test cannot be recovered from public review rows, and an empty public sample doesn't show that the test went smoothly.

Record the source surface (testing or public), collection window, app version when available, and denominator for each cohort. Don't assume two anecdotes are from the same person or that both refer to an identical bug. To check whether a fix held, compare public reviews for matching production versions separately from owner-authorized testing evidence.

The [TubeText Google Play Reviews + AI Insights Actor](https://apify.com/tubetext/google-play-reviews-ai) helps collect public review evidence. It does not grant Play Console access or retrieve private beta feedback. See [version versus review date](google-play-review-version-vs-release-date.md) for grouping guidance. Fictional counts only; no Console access or Actor run.
