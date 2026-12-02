# Follow the Google Play review page token, not the store rating count

For an app you manage, [Google Play's review API guide](https://developers.google.com/android-publisher/reply-to-reviews) documents a recent window for written reviews and a next-page token. The token indicates whether another page is offered. The public rating count is not the size of this export.

| Fictional response | Next action |
| --- | --- |
| 37 reviews with maxResults 50 and a nextPageToken | Save the page and fetch the given token. A short page alone is not a stop signal. |
| 50 reviews and no nextPageToken on a successful response | No further page was advertised for that query; don't keep guessing offsets. |
| Error on the next request | Keep the last successful page and resume or mark the export incomplete. Do not report this as the end. |

Keep the package name and query scope unchanged across pages. Use the official reviewId to deduplicate if a review appears twice, and export both your query time and the count of unique written reviews. If you stop for a limit or error, label the resulting sample accordingly. A completed traversal of the recent window is not a historical export; Google documents a separate Play Console CSV for older reviews of apps you manage.

[TubeText Google Play Reviews](https://apify.com/tubetext/google-play-reviews-ai) covers public Android review samples. The native owner API pagination contract is not a promise about the Actor's pagination, market coverage, or completeness. Check its [pricing](https://apify.com/tubetext/google-play-reviews-ai/pricing) before use. TubeText Labs maintains the Actor. Fictional examples only; no API or Actor run.
