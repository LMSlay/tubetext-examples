# Compare Meta ad age by start cohort, not just current creative format

A list of currently active ads can make an older format look more durable simply because newer formats have not had enough time to reach the age threshold. A second problem is that the creative visible today need not be the one visible when the record first ran.

*TubeText Labs. AI-written static example using fictional records, checked against public documentation on 23 December 2026. No Actor or ad account was run.*

## Use three separate observations

The [Meta Ad Library Actor output schema](https://apify.com/tubetext/meta-ad-library-videos/output-schema) documents optional fields including `adArchiveId`, `startDate`, `endDate`, `isActive`, `adFormat`, `imageUrls`, `videoUrl`, and `collationCount`. Inspect your actual outputs; age of an ad record is not age of each of its media assets. The schema lists image, carousel, text and video formats, not a verified dynamic-creative delivery history.

Keep these separate in your own research table:

1. **Ad record date:** the source-reported start date, used to calculate elapsed calendar days.
2. **Observation date and scope:** when you queried, which advertiser and country you included, and the selected active-status/format filters and caps.
3. **Observed format and asset evidence:** the format and media actually visible at that observation. Use separate first-observed dates for each verified asset. A signed video URL may expire; a URL change alone is not a verified media change.

Do not backdate a newly observed asset to the ad's start date. Preserve prior snapshot values instead of overwriting them.

## Check eligibility for a 90-day comparison

**Fictional example:** on 8 April 2026, compare entries that could have reached 90 calendar days since the reported start. The first four records were already in your earlier research panel. Two additional recent records were observed in April.

| Record | Reported start | Latest observed outcome on 8 Apr | Observed format | Elapsed days since start |
|---|---|---|---|---:|
| A | 1 Jan | Active | Image | 97 |
| B | 2 Jan | Reported inactive | Not checked | 96 |
| C | 3 Jan | Not returned in this search | Unknown | 95 |
| D | 4 Jan | Active | Carousel | 94 |
| E | 20 Feb | Active | Image | 47 |
| F | 1 Mar | Active | Carousel | 38 |

Records A–D have sufficient calendar follow-up for the age threshold. In this fictional panel, two of those four were observed active on 8 April, one was reported inactive, and one was not returned. Do not treat the last one as reported inactive or count the two observed-active ads as uninterrupted 90-day deliveries.

E and F are not yet old enough to meet the threshold. They must not be counted as 90-day failures. If the dataset was collected only from the active list at the end date, the omitted earlier records would be unknown, and a survival rate could not be calculated from that list alone.

## Keep the format at each observation

Suppose A was observed as a carousel on 1 April and as an image on 8 April. Both are invented observations for the same record. Keep both dates and formats; the image is first recorded in this research panel on 8 April, but its true introduction date is unknown. You cannot assign A's 97-day elapsed age to that image or conclude that the actual ad configuration changed at a known time.

For a format-stratified report, explicitly label the denominator:

- Current format mix among records returned as active.
- Age-eligible historical cohort outcomes, including unknowns.
- Actual format-specific delivery histories, only if independently available.

Those are different questions. The example's six dated records were checked locally for elapsed calendar days, eligible/excluded counts, active/inactive/unknown outcome counts and the two observed formats for A. It is not a live ad result.

## Why the distinction matters

In [this public research discussion](https://www.reddit.com/r/FacebookAds/comments/1yhlgvu/i_filtered_9882_meta_ads_down_to_500_what_the_79/), an author compared the current formats of older and newer reference ads. A commenter highlighted how recent starts were unable to reach the older-age category, and the author revised the interpretation. Their numbers are a selected research sample and self-reported methodology, not a controlled comparison of creative performance. The thread is not proof of any particular product's effectiveness.

For a practical shortlist, align comparable start cohorts, retain unknown outcomes, label later format observations, and disclose sampling limits. Ad duration, visible format and the count of ads sharing a creative do not establish actual spend, conversions, or profit. Testing your own original messaging with authorized campaign metrics is a separate job.

Optional paid collection: [TubeText Meta Ad Library](https://apify.com/tubetext/meta-ad-library-videos). Review [current pricing](https://apify.com/tubetext/meta-ad-library-videos/pricing) and capture scope before running. Public ads are reference material; respect content rights and avoid copying another advertiser's creative. This guide does not promise complete delivery history, dynamic variant attribution, or private campaign metrics.
