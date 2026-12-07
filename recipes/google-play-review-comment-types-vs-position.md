# Read the comment type before counting Google Play review replies

For an app you manage, the [Google Play Developer API](https://developers.google.com/android-publisher/api-ref/rest/v3/reviews#Comment) returns a `reviewId` and a `comments` array. A comment is either a `userComment` or a `developerComment`. Count reviews by review ID. Count replies from the developer variant, not by taking the first or last array item.

## Test a reply, a review without a reply, and an unexpected row

These fictional inputs intentionally put the reply first in the first record. This is a parser test, not an assertion about Google’s current ordering or a captured API response.

```json
[
  {"reviewId":"demo-a","comments":[
    {"developerComment":{"text":"Please try the latest update."}},
    {"userComment":{"starRating":1,"text":"The app closes at launch."}}
  ]},
  {"reviewId":"demo-b","comments":[
    {"userComment":{"starRating":4,"text":"Works for me."}}
  ]},
  {"reviewId":"demo-c","comments":[
    {"developerComment":{"text":"Thanks for letting us know."}}
  ]}
]
```

- A has one written review and one reply. Reversing the array should not change that result; the developer text must not go into themes or quotes attributed to reviewers.
- B has one written review and no visible reply.
- C is an intentionally incomplete test record. Flag it rather than turning a developer reply into a review. For **this fixture**, reply coverage among the two valid written reviews is **1/2**. If an input unexpectedly contains repeated variants, flag it for inspection rather than silently choosing an array position.

If you record update timestamps, keep each variant’s `lastModified` with its own text. That field describes the current variant's last change, not necessarily the first time anybody replied. [Google’s Reply to Reviews guide](https://developers.google.com/android-publisher/reply-to-reviews) covers access for apps you manage.

For public comparison, [TubeText Google Play Reviews + AI Insights](https://apify.com/tubetext/google-play-reviews-ai/output-schema) documents flattened review and developer reply fields. It is not the owner API’s union format; don't assume the public rows include the same identifiers or history. No live API, Actor or real customer text was used here.
