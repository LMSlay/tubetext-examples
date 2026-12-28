# Separate Apple's generated review summary from a current review sample

A summary shown on an App Store product page is not a real-time count of all complaints, and may not represent your latest review export. This matters when an app has just shipped a fix.

## Three different observations

1. **Storefront summary:** Record the app identifier, country/region, displayed summary, observation time, and when it was generated if you have authoritative access to that date. Apple's [developer guidance](https://developer.apple.com/app-store/ratings-and-reviews/) states summaries are generated from user reviews and updated periodically, and availability varies. [WWDC25's App Store Connect session](https://developer.apple.com/videos/play/wwdc2025/328/) describes the last-generated date visible to the app's authorized team.
2. **Reviewed rows:** Record the actual returned review IDs, collection time, language/market, sorting and version/date filter. A report based on those rows is about that bounded sample, not the entire user population.
3. **Released change:** Record the actual release date/identifier and supported claim separately. A reported fix is not proof of incident resolution; version-matched observations and appropriate testing are needed.

Apple's [research description](https://machinelearning.apple.com/research/app-store-review) outlines filtering and topic selection, considering more than frequency alone. It produces short, balanced text rather than publishing exact topic counts or the source membership for each summary. Do not treat absence of a phrase from a summary as a count of zero issues.

## Static example: one fictional app

Assume US English storefront observations in UTC. On Monday the summary mentions crashes and useful features. A new version is released Tuesday at 10:00. Thursday a refreshed review sample contains 50 distinct reviews, of which 20 have confirmed new-version identifiers, 20 have older version identifiers and 10 have no confirmed version. Four of 20 new-version reviews mention crashes; 8 older-version reviews mention crashes; 2 unknown-version reviews mention crashes.

- New-version sample: 4/20 = **20%** of written reviews mention crashes.
- Older-version sample: 8/20 = **40%**.
- Unknown-version sample: 2/10 = **20%**, not assignable to a release.
- Whole collected sample: 14/50 = **28%**, but mixes versions. The 20 percentage-point difference between confirmed version groups is descriptive, not causal.

The summary observed Thursday still mentions crashes. If its recorded generation was Monday, the summary predates release and cannot establish post-release incidence. If generation time is unknown, its observation time alone does not prove it incorporates Thursday's sample. If a later summary omits crashes, don't equate that to zero new-version crash reports. If another storefront has no summary visible, record unavailable/not observed rather than no complaints.

## Fit with a public review export

[TubeText App Reviews](https://apify.com/tubetext/google-play-reviews-ai/output-schema) documents public review rows for Google Play and Apple's App Store, including review text and available version/date fields, plus an optional report. The [public listing FAQ](https://apify.com/tubetext/google-play-reviews-ai) currently contains conflicting statements on iOS coverage. As of December 28, 2026, actual iOS retrieval coverage has not been verified for this guide. Do not assume that the documented cap or coverage is attainable. Use an independently verified, authorized review export and preserve source rows, report sampling boundaries and storefront identity. The documented tool does not expose Apple's proprietary summary source cohort or private App Store Connect generation record, nor confirm fixes/crash telemetry. The above is a fictional static arithmetic and timing example; no review collection or paid Actor was run.
