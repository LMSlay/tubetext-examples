# Split Google Play reviews when two builds share a version label

A hotfix can have a new Android build number while keeping the same version name on screen. If you merge reviews on the visible label, you may miss which build the complaints describe.

[Android's versioning documentation](https://developer.android.com/studio/publish/versioning) distinguishes the internal integer `versionCode` from the displayed string `versionName`. The [authorized Google Play reviews API](https://developers.google.com/android-publisher/api-ref/rest/v3/reviews#UserComment) can record `appVersionCode` and `appVersionName` for the installed app at review time when those fields are present. They are app metadata, not the exact time a bug occurred.

## Worked example: one label, two builds

Five fictional written reviews all show version `2.4`. Within the same app package and sample, the rows break down like this:

| Version name | Version code | Blank-screen mentions | Reviews read |
| --- | ---: | ---: | ---: |
| 2.4 | 24001 | 2 | 2 |
| 2.4 | 24002 | 0 | 2 |
| 2.4 | Unknown | 1 | 1 |

If you have only the display label, report three mentions in five sampled reviews for `2.4`. If you have the build codes, the two known-build cohorts above are better starting points for reproducing the report. The unknown row remains unknown. Zero mentions in two reviews is not proof the second build fixed the issue; users may be describing something that happened before they updated.

1. Keep package name, version label and build code separate. Don't reconstruct build codes from the marketing label, release date or today's store listing.
2. Keep the raw review text and sampling criteria. For an app you manage, compare authorized crash or support evidence before calling a pattern a regression or fix.
3. For public research, [TubeText's Google Play Reviews output schema](https://apify.com/tubetext/google-play-reviews-ai/output-schema) documents an optional `appVersion` field, not a separate build code. Use only the granularity present in your export. [Separate build metadata from the review date](google-play-review-version-vs-release-date.md) when measuring release windows.

The counts were checked with a synthetic five-row fixture. No app, live review, API request or Actor run was tested.
