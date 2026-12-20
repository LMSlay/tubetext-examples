# Verify App Store review changes after a release

Use this check when a fix ships and support needs to reconcile an older App Store review. The question is whether the reviewer updated the issue, not whether a reply was sent.

1. **Before release:** Capture the app and storefront, review ID (if your authorized source supplies it), rating, text, and observation time. Link that record to the exact issue and the release note that describes the fix. A symptom that is not an exact match stays in triage.
2. **After release:** Record when and where the fix was made available. A review created after that date does not establish the installed version. During a phased rollout, users may also download the release manually.
3. **Track the reply separately:** Save the reply state and its timestamp. App Store Connect can show a pending response before it is public; the response's `lastModifiedDate` is about the developer's reply, not the customer's edit.
4. **Compare two observations of the same review:** Compare rating and text independently. If the source can't identify the same record reliably, mark the comparison indeterminate. Record the observation interval, not a guessed time of edit. Report the issue as resolved only if the reviewer confirms the relevant symptom no longer occurs or you have independent evidence that justifies closing the engineering issue; keep those two conclusions separate.

| Synthetic observations | What to record |
| --- | --- |
| The reply changes from pending to published; the reviewer text and stars are unchanged | Reply published; no reviewer change observed |
| The same review changes from 1 to 4 stars but still describes the same broken swipe gesture | Rating changed; symptom not confirmed fixed |
| The same review is edited to say “Swipe works after I updated” | Reviewer reports recovery; exact installed version remains unknown unless verified |
| The review is missing from the next page | Not observed in that sample; not proof of deletion or resolution |

Sources: [Apple's ratings, reviews, and responses guide](https://developer.apple.com/app-store/ratings-and-reviews/), [App Store Connect response workflow](https://developer.apple.com/help/app-store-connect/monitor-ratings-and-reviews/respond-to-reviews), [read a customer review](https://developer.apple.com/documentation/appstoreconnectapi/get-v1-customerreviews-_id_), and [Apple's phased-release rules](https://developer.apple.com/help/app-store-connect/update-your-app/release-a-version-update-in-phases/).

The examples are synthetic. This checklist uses your own authorized review observations; it does not demonstrate a live integration, iOS coverage from a third-party product, or a way to infer a customer's installed version from public reviews.
