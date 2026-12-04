# Google Play review flow completed: did anyone submit a review?

No submission signal comes back from the Android in-app review flow. Its completion callback does not tell your app whether the dialog appeared or whether someone left a star rating or review. Log the callback as a callback, not as a conversion. [Android integration guide](https://developer.android.com/guide/playcore/in-app-review/kotlin-java)

## Count what you actually observed

| Fictional weekly observation | What you can say |
| --- | --- |
| App called `launchReviewFlow` 100 times | 100 launch calls, not 100 users or impressions |
| App saw 92 completion callbacks in the measurement window | 92 observed callbacks; don't infer what happened on screen or why the other eight weren't observed |
| Owner dashboard counted 24 ratings; public sample found six new written reviews in its defined scope | Two separate store measurements. Neither identifies ratings or reviews caused by those launch calls. |

Do not publish “24% conversion” by dividing the store's 24 ratings by the 100 calls. Some ratings can come from outside the prompt, ratings can have no text, and you don't know how many people saw the prompt. Even 92/100 describes observed callback coverage only if the numerator is actually joined to those calls. If a button opens the store instead, a click still isn't a review submission.

1. Keep launch calls and completion events under explicit names, for example `review_flow_launch_called` and `review_flow_completed`. Continue the normal app experience after the flow, as Google recommends.
2. Don't build a retry rule around an assumed quota. Google documents a time-bound display quota but does not guarantee a fixed interval. For an explicit “Rate this app” action, its guidance is to link to the Play Store rather than trigger a dialog that may not display. [Google Play review quotas](https://developer.android.com/guide/playcore/in-app-review#quotas)
3. Use the owner dashboard to observe rating trends. If you're inspecting public written feedback, label storefront, dates, sort, cap and whether review IDs were deduplicated. Keep those results separate from prompt telemetry and [from the displayed store rating](app-store-rating-vs-written-review-sample.md).

[TubeText App Reviews](https://apify.com/tubetext/google-play-reviews-ai) can collect supported public written feedback for a review sample. It does not get Android review-dialog exposures, submissions attributed to a callback, or private app telemetry. Example only; no application, analytics events or Actor ran.
