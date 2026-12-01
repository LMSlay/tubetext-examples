# Google Play review export: recent changes, monthly history, or a competitor sample?

Start with the question you need to answer. A response from the recent-change API and an old row in a monthly report can be about the same review.

| Job | Source | What not to assume |
| --- | --- | --- |
| Read recent written feedback for an app you manage | [Google Play Developer API: Reply to Reviews](https://developers.google.com/android-publisher/reply-to-reviews) | Google limits the list to written reviews created or modified in the last week. An old review edited yesterday is not a new review. |
| Backfill history for an app you manage | [Play Console monthly reviews CSV](https://support.google.com/googleplay/android-developer/answer/6135870#reviews) | This is an authorized account export, not a public-history endpoint. Read CSV fields by header, and keep submit, last update and developer reply timestamps separate. |
| Compare publicly visible feedback for apps you don't manage | [TubeText public App Store and Google Play reviews](https://apify.com/tubetext/google-play-reviews-ai) | A selected country, language, sort and cap describe a sample, not the app's entire historical archive. Don't add its rows to the owner report's denominator. |

### Three illustrative rows

This is a synthetic, normalized worksheet, not Google's exported CSV or an Actor response. Blank values are unknown, not zero.

```csv
source,row_label,submitted_utc,user_updated_utc,developer_replied_utc
owner_csv,old_review,2026-10-04T11:00:00Z,2026-11-28T12:00:00Z,2026-11-29T14:00:00Z
owner_csv,new_review,2026-11-29T09:30:00Z,,
public_sample,comparison_review,,,
```

The first row is an October submission and a November edit. The developer reply is a separate event. The second is a November submission; its missing update time does not prove no edit ever occurred. In the third row no reliable distinct timestamps were supplied in this illustrative worksheet: don't invent them or include the row in an owner-app reply timing metric.

For a historical backfill, verify the months present, confirm the file's encoding, and keep the original private. Don't assume the private CSV and the recent API expose an identical ID field: compare the documented review link and API review ID before using either to match records. Don't join on review text alone. For a public comparison, pick country, language, sort and a small cap up front; leave AI off if you only need rows and consult the [input schema](https://apify.com/tubetext/google-play-reviews-ai/input-schema) and [pricing](https://apify.com/tubetext/google-play-reviews-ai/pricing). No owner account export, live API request or Actor run was performed for this example.
