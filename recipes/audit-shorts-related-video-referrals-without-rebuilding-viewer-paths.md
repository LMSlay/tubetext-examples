# Audit related-video traffic in a three-part YouTube Shorts series

A creator who links three Shorts in order may see traffic entering each destination without knowing whether the same viewers completed the whole series. Keep the intended links, the destination's reported aggregate referral traffic, and a person's viewing sequence separate.

## Evidence sources

- Your own link manifest: the source Short ID, intended destination ID, and when the link was active. The [YouTube Help article](https://support.google.com/youtube/answer/14075157) explains how eligible creators can link to another video on their channel.
- [TubeText YouTube Channel Analytics](https://apify.com/tubetext/youtube-channel-analytics) can provide public channel and recent-video context. Its [published output](https://apify.com/tubetext/youtube-channel-analytics/output-schema) is not the channel owner's private traffic-source report or a record of individual journeys.
- An authorized owner's [YouTube Reporting API traffic-source report](https://developers.google.com/youtube/reporting/v1/reports/channel_reports), `channel_traffic_source_a3`, can include date, channel ID, destination video ID, traffic-source type, referring detail, views and other dimensions. The [dimension reference](https://developers.google.com/youtube/reporting/v1/reports/dimensions#traffic_source_type) defines type 32 as related-video links in the Shorts player; where provided, its detail identifies the referring video. Type 24 is the ordinary Shorts experience, not that link.
- The [December 3, 2026 revision notice](https://developers.google.com/youtube/analytics/revision_history) documents those source details and the targeted-analytics source label `SHORTS_CONTENT_LINKS`. This does not establish complete historical availability or that every targeted query supports the referring detail. Use the authorized bulk report for source-ID rows when available.

## Review a referral export

1. Use stable video IDs for all series parts. Verify the link manifest for the reporting dates; a link configured today may not have been active last week.
2. Select the owner's authorized report and a fully available date range. Match channel, destination video, type 32, and nonempty referring-video ID. Retain other traffic-source rows separately.
3. Preserve the country, subscription and other dimensions when reviewing rows. If aggregating, sum only disjoint rows within the same report and date scope. A newer backfill replaces an earlier report for the same period; don't add the two versions.
4. Keep rows with missing referring detail in an unassigned bucket. [YouTube's reporting documentation](https://developers.google.com/youtube/reporting/v1/reports#data_anonymization) describes privacy-related aggregation. Absence of a matching source ID is not proof that nobody used the link.
5. Compare the observed edge counts with the intended edges. These counts reflect destination activity associated with the reported source, not unique visitors or clicks per source impression. The report is aggregated, not a session log.

## Fictional worked example

The series is A → B → C → F (full video). The following are invented, already condensed report rows for one complete day; the placeholder IDs are not real videos. Assume the links were unchanged for that day.

| Destination | Type | Referring detail | Views reported | How to classify |
|---|---:|---|---:|---|
| B | 32 | A | 25 | Matches A → B |
| C | 32 | B | 9 | Matches B → C |
| F | 32 | C | 6 | Matches C → F |
| C | 32 | NULL | 4 | Related-video views with unknown referring video |
| B | 24 | — | 200 | Separate feed traffic |
| F | 32 | X | 3 | Different known referring video |

Three intended edges have matching rows. The 6 reported destination views on the last edge do not prove that six viewers watched A, B and C in order. The 4 unassigned C views cannot be allocated to B without a source ID. The 3 views from X are not part of C → F. Even if all three matching edges have traffic, the aggregate data cannot tell how many people followed the complete path.

For a series review, keep the original report rows alongside the creator's link manifest and actual upload dates. Check missing or unexpected links first. If the owner wants to compare different end-of-video prompts, collect the appropriate first-party observations for each change; don't treat a before-and-after total as a randomized experiment.

This is a static review example. No live Actor, Reporting API job, YouTube account connection or series has been run. Use only data you are authorized to access and follow [YouTube's developer policies](https://developers.google.com/youtube/terms/developer-policies).
