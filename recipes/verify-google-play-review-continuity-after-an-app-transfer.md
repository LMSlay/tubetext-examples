# Verify Google Play review continuity after an app transfer

A new developer account does not start a new app review history. [Google's transfer documentation](https://support.google.com/googleplay/android-developer/answer/6230247?hl=en) says ratings and reviews move with the app, but bulk export reports and certain financial reports stay with the original account. Older orders also stay with the original account. Treat a broken reporting connection as a separate issue from missing reviews.

## Before and after the handoff

1. **Before:** Record the exact package ID, handoff date and cutover timezone. Save permitted historical reports from the original account if the new owner needs them and the handoff authorizes sharing them. Keep ownership and report scope with each file; do not publish customer or financial records.
2. **After:** In the target Play Console, confirm the same package ID and open its ratings and reviews. Check a few known reviews spanning earlier releases against approved records. Separately verify the export or reporting job has the intended account, permission, package and date range. Do not automatically reuse the previous account's credentials.
3. **For public monitoring:** Compare the same package, country/language and time window, with the same collection cap. Keep the developer display name separate from package identity. A missing public sample row is not proof a review failed to transfer, and a public sample can't validate private report access.
4. **Log the outcome separately:** record what was visible in Play Console, which old files were archived, what the new reporting job actually retrieved, and what remains unknown. Preserve prior versions of a review when comparing edits instead of treating changes as new reviewers.

**Fictional example:** After transfer, a target console still shows three old reviews selected for the handoff check, but the former export location has no files in the target account. That's evidence those sampled reviews remain visible, not evidence all historical reports transferred. Reconcile the authorized archives and recheck the job under the new account before reporting a gap in review activity.

The [TubeText app review Actor](https://apify.com/tubetext/google-play-reviews-ai/input-schema) can be considered for the separate public sample, subject to its documented scope. This checklist is not an Actor run, an archive recovery method or an assurance of exhaustive history.
