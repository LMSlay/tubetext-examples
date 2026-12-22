# Google Play ratings are not the denominator for comment coverage

If Google Play shows 1,000 ratings and your export contains 80 written reviews, you cannot report “8% of reviews exported.” The numerator and denominator may count different things across different windows.

[Google's Reply to Reviews API](https://developers.google.com/android-publisher/reply-to-reviews) returns recent written comments on production versions of apps you manage. A star rating with no written comment does not produce a row in this API. Public comment samples have their own scope, and [Google explains that the user-facing rating is weighted toward more recent ratings](https://support.google.com/googleplay/android-developer/answer/138230). Do not compare it to the arithmetic mean of exported comment stars as a completeness test.

| Fictional input | Appropriate conclusion |
| --- | --- |
| 1,000 ratings shown, 80 public written reviews exported | 80 written reviews in the captured sample; completeness unknown. |
| 10 of those 80 written reviews mention a sign-in issue | 12.5% of this captured sample mention it; no estimate of all users or ratings. |
| First 80 rows reached the configured cap | Mark the export capped; do not label it the complete comment window. |
| App owner's authorized source shows a recent written review missing in the public sample | Record the source and time of each observation. Check date, sort and scope; do not infer deletion. |

For [TubeText Google Play Reviews](https://apify.com/tubetext/google-play-reviews-ai), report the package, requested storefront and language, sort, row cap and capture time with any public sample. Only report written-review coverage if you have an independent written-review denominator with matching scope. These examples are illustrative; no app-owner account or Actor was accessed for the example.
