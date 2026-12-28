# Compare Google Play rating improvements within original-star cohorts

A support team sees more returning reviewers raise their stars after a reply. Is the reply responsible? First check which users are counted and what their **original** ratings were.

Google's [Play Console ratings and reviews help](https://support.google.com/googleplay/android-developer/answer/138230?hl=en) describes an Updated Ratings view for users who came back to change their review or rating. It separates those who received a response before returning from those who did not. The proportions are about these returning users; they are not the fraction of everyone who ever reviewed the app.

## A fictional comparison

| Original stars | Returned after reply | Raised stars | Returned without reply | Raised stars |
| --- | ---: | ---: | ---: | ---: |
| 1 | 80 | 32 (40%) | 20 | 10 (50%) |
| 4 | 20 | 2 (10%) | 80 | 16 (20%) |
| Pooled | 100 | 34 (34%) | 100 | 26 (26%) |

The pooled rates favor the replied group by eight percentage points. Yet within each original-rating group the replied group is lower by ten points. The sample composition reverses the comparison. Neither direction proves that replying causes rating changes; time, incident severity and how staff prioritize reviews could explain the patterns. A review that started at five stars has no room to increase.

If you have permission to maintain a history for your own app, use stable review identifiers, the original or earliest observed rating (label which), reply timing and the subsequent rating. Keep unchanged text-only edits, lower ratings, missing follow-up, and unknown event order separate. Select the same observation period and document the cutoff. A disappearing row from a capped export does not establish a deletion. Do not withhold support or solicit better ratings to produce a test result.

Report the number of eligible original reviews separately from the number of observed returners. Use a common baseline-rating mix if you report a standardized descriptive comparison. With an equal 50/50 mix in the fictional table, for instance, the two rates are 25% and 35%, not 34% and 26%. Any causal claim would need a suitable design and evidence beyond this table. Google Play's observed aggregate need not expose your requested strata; if the underlying authorized history is unavailable, leave the comparison unresolved.

## What a public export can establish

The [TubeText public app-review output schema](https://apify.com/tubetext/google-play-reviews-ai/output-schema) provides current rating and review details with developer-response fields for Google Play. It is useful for examining the current public sample. The documented output does not promise a complete, timestamped sequence of original ratings, each edit, notification and follow-up. A visible reply and the current star rating are insufficient to recreate the Updated Ratings cohorts. See [reply coverage versus response time](google-play-review-reply-coverage-vs-response-time.md) and [only-new versus reply audit](app-reviews-only-new-vs-reply-audit.md).

For your own app, check the authorized Play Console review history and updated-rating report before paying for a new export. Use the [current Actor pricing page](https://apify.com/tubetext/google-play-reviews-ai/pricing) for any optional public-review collection.

TubeText Labs maintains the linked Actor. The table is a static arithmetic example made for this guide; no customer reviews, Play Console accounts or Actor runs were used.
