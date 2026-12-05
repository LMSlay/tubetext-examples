# Separate an ad's reported start date from when you first saw it

If an ad first appears in Thursday's export with a start date of Tuesday, don't label it a Thursday launch. You have two observations from two different clocks.

| Evidence | Fictional value | What it records |
| --- | --- | --- |
| Library-reported start | Tuesday, date only | The source's reported start, not an exact impression time. |
| First saved snapshot with this ID | Thursday, 09:00 UTC | When your monitoring dataset first observed it. |
| Prior comparable snapshot | Wednesday, 09:00 UTC | The exact ad wasn't in that saved result. This does not prove it had zero delivery. |

1. Keep the [TubeText Meta Ad Library export](https://apify.com/tubetext/meta-ad-library-videos/output-schema)'s `adArchiveId` and `adLibraryUrl`, with its optional `startDate` unchanged. Add your own observation timestamp and search scope beside them. If the source provides only a date, don't invent midnight UTC or hour-level precision.
2. Use **reported start date** when grouping starts and **first observed** when making a discovery or analyst-review queue. Leave the reported start unknown when missing rather than substituting your collection time. Keep the first observation for an ID even when you see it again.
3. Check the source before explaining a gap. [Meta's Ad Library](https://business.facebook.com/ads/library) says an ad may take up to 24 hours after its first impression to appear. Your own snapshot frequency, country, filters and result limit add other possible gaps. Two time fields alone do not isolate the delay or tell you how much the ad spent.

See also [how to handle an ad missing from a later export](meta-ad-library-missing-from-next-snapshot.md). These rows are fictional. No live ad, performance metric, or Actor run was evaluated.
