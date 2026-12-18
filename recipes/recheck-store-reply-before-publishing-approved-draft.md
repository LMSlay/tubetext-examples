# Recheck the official store reply before publishing an approved draft

An approval can still be valid for a draft while no longer being valid for the reply it would replace. A teammate may answer the same review in the store console after your queue was synced.

1. Save the store, app identifier, stable review ID, approved draft and the store reply that was visible when approval was given. Distinguish verified “no reply” from “reply state unknown.” A public review export can help with triage, but a blank or missing reply field is not proof that the merchant has not answered.
2. Immediately before a separately authorized publish, reread the current reply through the owner-authorized store interface using the same identifiers. If the reply appeared, changed, or disappeared since approval, stop and show the difference. A pending reply is not an empty state. If the read fails or the review isn't available in the current API window, hold instead of guessing.
3. Keep the newer reply unless the approver explicitly confirms the overwrite after seeing it. A read followed by a write isn't atomic: another edit can still land in between. When you can't tolerate that risk, coordinate a single writer and verify the reply after the authorized write. Don't claim that a freshness check prevents every overwrite.

| Fictional state at approval → current store state | Decision |
| --- | --- |
| Verified no reply → verified no reply | Keep the separately approved path eligible. |
| No reply → teammate's published or pending reply | Hold and show the new reply. |
| Existing reply → different or deleted reply | Hold and ask for a decision on the current state. |
| Any state → read unavailable | Hold. Don't treat unavailable as absent. |

The [AsoBeast request](https://github.com/AsoBeast/asobeast/issues/1184) describes the stale-queue situation. Google's [Reviews reply method](https://developers.google.com/android-publisher/api-ref/rest/v3/reviews/reply) can update an existing reply, and [Apple documents a response per review](https://developer.apple.com/documentation/appstoreconnectapi/customer-review-responses). [TubeText Google Play Reviews](https://apify.com/tubetext/google-play-reviews-ai) supplies review data for triage, not authoritative pre-publish state, approval or posting. The cases above are synthetic; no reply was sent.
