# App Store reviews after a release are not necessarily reviews of that version

If you want to know whether version 4.2 introduced a crash, a list of reviews written after release day is a time sample, not a version sample. Apple documents two separate App Store Connect endpoints for apps you manage.

| Question | Use |
| --- | --- |
| Which written reviews for my app were created after release? | [App-level review list](https://developer.apple.com/documentation/appstoreconnectapi/get-v1-apps-_id_-customerreviews), then keep the date range you need. |
| Which written reviews does Apple associate with my app version? | [Version-level review list](https://developer.apple.com/documentation/appstoreconnectapi/get-v1-appstoreversions-_id_-customerreviews), using the App Store Connect version resource ID. |

See Apple's [customer reviews overview](https://developer.apple.com/documentation/appstoreconnectapi/customer-reviews?changes=_5) for the two endpoints and supported review filters. These are publisher-side endpoints, not public competitor export routes. The version resource ID is not the displayed version string.

## Reconcile the two lists

1. Use the same app, platform, territory and review filters for both lists. Follow pagination within that scope. Preserve the review resource ID, date, rating and whether it appeared in the target version's list.
2. Keep reviews that appear only in the app-level list as **not confirmed for the target version**. Don't assign them to 4.2 just because the author wrote after launch.
3. Count distinct written reviews rather than adding the two lists together. Compare complaint shares only with the right denominator, and don't treat them as the fraction of all users affected.

**Synthetic example:** 12 reviews were written after launch. Seven also appear in the 4.2 version list. Three of the 12 mention crashes, but only two are in the overlap. Report two crash mentions among the seven overlapping reviews, not three attributable to 4.2. The overlap is a time-and-version cohort; it is not all 4.2 reviews if there are rows outside your date filter.

No App Store Connect account, customer data or Actor run was used for this example.