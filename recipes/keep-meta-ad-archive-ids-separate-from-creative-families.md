# Keep Meta ad archive IDs separate from creative families

An ad that first appears on Friday may use the same video and offer as one spotted on Monday. Keep the new library record without counting it as a new creative concept or proof of performance.

[Meta's Ad Targeting dataset schema](https://developers.facebook.com/documentation/ad-targeting-dataset/table-schema) describes how edits, including targeting or spend settings, can lead to separate archive IDs. One ID can also contain multiple cards or versions. That's documentation for that dataset, not a way to tell which edit caused a particular public record. The [Archived Ad reference](https://developers.facebook.com/docs/marketing-api/reference/archived-ad/) distinguishes creation time from delivery start and stop dates.

| Synthetic snapshot | What was observed | What to record |
| --- | --- | --- |
| Monday: archive A | Page X, video V, offer O | Record A, creative family X/V/O, first seen Monday |
| Friday: archive B | Same page, verified video and offer | Record B separately; link to the same observed family |
| Friday: archive A absent from this search | A not returned | Mark not observed in this search, not paused or deleted |

Count two archive records and one observed family if the matching evidence holds. Don't fill missing days or assume continuous delivery. If the actual media or offer cannot be verified, leave the family link provisional.

Store the archive ID, observation time and visible source URL; record creation, delivery start and first observed time separately when known. Preserve the search scope and filter settings for each snapshot. If delivery is reported as active, that status is not spend, return on ad spend or proof the creative won. Keep any authorized campaign performance dataset separate.

[TubeText Meta Ad Library Videos](https://apify.com/tubetext/meta-ad-library-videos) documents public ad research. Check what your export actually includes; this fictional example doesn't verify an Actor run or claim access to private performance or complete ad history.
