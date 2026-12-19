# Keep review edits and replies out of new incident counts

A user can revise one Google Play review after a developer replies. Treat review identity, the observed user edit, the developer reply, and verified resolution as four different facts. Otherwise, one unhappy customer can become two complaints, or a new reply can be counted as a fix.

For publisher-owned apps, [the Google Play review resource](https://developers.google.com/android-publisher/api-ref/rest/v3/reviews?hl=en) documents a native review ID and separate modified timestamps for user and developer comments. Use the exact app/store-scoped ID when present. A timestamp on the latest sampled version is not necessarily when the review was first written. If you lack a prior snapshot, don't infer what changed.

| Synthetic snapshots | Count or label |
| --- | --- |
| Same ID, same user text and rating, new developer reply. | One new reply observed, zero additional user complaints. |
| Same ID, 1★ becomes 4★ after a reply. | One observed rating edit. Later timing does not establish that the reply caused it or the issue is fixed. |
| Same ID, edit adds a different symptom. | Update the existing record and flag the new symptom. Do not create a second review. |
| Same apparent username and text, no exact native ID. | Flag a possible match, don't merge or count a confirmed edit. |
| Previously seen review is absent after pagination stops early. | Coverage unknown; do not label it removed. |

Keep the observation date, source, native ID availability and period coverage with any report. Confirm a fix from release notes plus runtime or support evidence, depending on the issue. A [vendor-hosted HyperHug case](https://appfollow.io/case-studies/hyperhug-review-automation-rating-lift) illustrates a large reply backlog and subsequent ratings edits, not a controlled measurement of resolution.

For public Play review exports, see [TubeText's documented input](https://apify.com/tubetext/google-play-reviews-ai/input-schema). This is an external triage worksheet, not a promise that an export includes native review IDs, publisher-side timestamps, complete edit history or resolution status. No paid run was used; all five cases are synthetic.
