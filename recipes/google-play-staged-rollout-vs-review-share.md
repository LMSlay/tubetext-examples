# Why a 10% Google Play rollout does not predict 10% of your reviews

A staged update percentage controls eligibility, not when each person installs, whether they leave a review, or which reviews appear in your export. [Google Play's rollout docs](https://support.google.com/googleplay/android-developer/answer/6346149) also note that halting stops additional users from receiving that rollout; it does not remove the version from users who already have it.

**Static example:** For a 10% eligible rollout, you read 40 public reviews the day after release. Six show the new version, 24 show the previous version, and 10 have no version. Report six of 30 version-known reviews in the sample for the new build and 10 with unknown version. Neither six of 30 nor six of 40 is the install share. Six also does not imply that the other 34 used the old build.

1. Freeze the public source, country/language, sorting, time window and cap. Keep unknown versions as a separate group.
2. If you have approved publisher data, use the installed build value where present. The [publisher review schema](https://developers.google.com/android-publisher/api-ref/rest/v3/reviews) distinguishes app version code/name from last modified time. Don't assume those publisher-only fields exist in every public export.
3. Describe reviews as signals. Use the appropriate Play Console install or Android vitals cohort, if you own the app, for claims about exposure or crash rates. Do not divide complaints by the rollout setting.

[TubeText Google Play Reviews](https://apify.com/tubetext/google-play-reviews-ai) offers public feedback samples. For a competitor app, report only observed review labels and coverage; rollout configuration and actual installs are not verified by the sample. This example did not run the Actor or read a Play Console account.
