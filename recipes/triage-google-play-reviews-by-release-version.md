# Triage a Google Play release without mistaking public silence for a clean launch

Google Play says new submissions are generally held back for about 24 hours before they appear publicly, and investigations can hold them longer. The app owner can see and reply to new reviews in Play Console during that delay. Twenty-four hours is not a guaranteed publishing deadline. [Google Play ratings and reviews](https://support.google.com/googleplay/android-developer/answer/138230).

## Keep two separate clocks

| Evidence | What to write down | What it can support |
| --- | --- | --- |
| Owner's release and Play Console | Release version, rollout start time, rollout scope, review query window and version filters. | Early triage for your own app. Confirm a crash or regression with telemetry or reproduction, not review text alone. |
| Public Google Play export | App ID, collection time, selected country/language, newest sort, cap and delivered review count. Keep app version as supplied. | Later comparison for your app or public competitors. Empty means no matching rows observed, not that no one complained. |

Run the owner-side check when the release goes out; compare a public export later as a different observation, not a delayed replica of the Console. Keep the first capture's timestamp when replacing or refreshing the file.

### Three fictional handoff rows

- **6 hours after rollout:** Play Console shows three version-matched login reports; the public export shows none. Open a login investigation using the owner-side evidence. Label the public export early, not contradictory.
- **32 hours after rollout:** The public export contains ten login complaints, four with the new version, three with an older version, and three with no version. Report all three counts separately. Do not call this a rate without a valid denominator.
- **A positive review was visible Monday and is absent Wednesday:** Record the exact observation windows and filters. This does not show that Google deleted it; check the owner's review history and filters before drawing a conclusion.

[TubeText's Play reviews Actor](https://apify.com/tubetext/google-play-reviews-ai/input-schema) documents an app input, newest ordering and a bounded export. The public README shows `appVersion` on a review row. Treat any missing version as unknown, keep public samples separate from owner data, and check current charges before collecting. This is a worksheet example, not a live Actor run or a release alert.
