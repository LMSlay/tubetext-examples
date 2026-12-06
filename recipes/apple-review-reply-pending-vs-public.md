# A missing App Store reply does not prove nobody responded

A public review snapshot shows what was visible at capture time. It can't tell you whether a developer has a pending response or how many times that response was edited.

[Apple's response help](https://developer.apple.com/help/app-store-connect/monitor-ratings-and-reviews/respond-to-reviews/) says that only one response per review appears publicly. Responses may take up to 24 hours to appear, and App Store Connect shows them as pending until then. [Apple's review overview](https://developer.apple.com/app-store/ratings-and-reviews/) also explains that the latest response is the one shown.

| Fictional evidence | Safe statement |
| --- | --- |
| 09:00 public capture, review R has no visible response | No reply observed in that capture |
| 09:30 authorized App Store Connect view, R shows a response as pending | A reply was submitted but is not yet confirmed public |
| 16:00 public capture, R has a visible response | A reply was observed by 16:00; the actual publish time is unknown |
| Next morning, R has a revised response | Keep either version you actually captured, with capture times; do not infer a second separate reply |

Use review ID, storefront, capture time and source for each record. Record `pending` only when you actually have the relevant authorized owner view, and never calculate a support response time from the first appearance in a periodic public export. Public samples cannot confirm the reviewer's draft history or moderation status.

If you are comparing publicly visible competitors, report reply coverage only for the captured sample. The [TubeText App Reviews API](https://apify.com/tubetext/google-play-reviews-ai) collects review text from Google Play and the Apple App Store, but documents developer replies for Google Play only. It does not access your private App Store Connect workspace. See [how to summarize visible Google Play replies](google-play-review-reply-coverage-vs-response-time.md). All records above are fictional. No account or Actor was accessed.
