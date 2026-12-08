# Compare Google Search clicks with YouTube external views without inventing a conversion rate

Use the two dashboards to answer different questions about the same video. A Search Console platform property reports discovery of platform content through Google surfaces. YouTube's Reach report describes where views of the video came from. Neither report alone identifies the viewers who went on to click your product link.

| What you want to know | Where to check | What the number does not prove |
| --- | --- | --- |
| Did the video get clicked from Google Search? | The verified YouTube platform property's Performance report, filtered to that video and the relevant Google surface | That the viewer opened YouTube or started an eligible playback. A click that opens the Google video viewer can count. |
| Did viewers arrive through external sources? | YouTube Studio → that video's Reach tab → External sources | That every external view came from Google Search. Other websites and apps can embed or link to the video. |
| Did this video send visitors to a product? | An already tracked product-link click or a separately tagged arrival, if available | A successful signup, paid use or net revenue without a matching downstream record. |

Sources: [Search Console platform properties](https://support.google.com/webmasters/answer/17148418) and [YouTube Reach](https://support.google.com/youtube/answer/9314355).

## Build one row for each video

1. Match the video ID, not only the title. Record the dates and time-zone basis in both reports. Use complete days after the newer property has collected data. If a series is unavailable for that period, enter unknown rather than zero.
2. Keep the counts in separate columns. If YouTube reports specific external sites, keep that source detail with its own total; don't silently equate it with Search Console click counts.
3. Only compute a funnel rate when the measurement connects the actions for the same eligible cohort. These two aggregate dashboards do not supply that link.

### Synthetic check

Over a shared complete period, a fictional video shows 50 Google Search clicks and 22 YouTube external views. Some of the 50 may open in Google's viewer, and some of the 22 may come from an embedded blog player. `22 / 50 = 44%` is arithmetic, not an observed click-to-play rate. For a newly verified property with no report data yet, label Search clicks unavailable and keep the measured YouTube views separately.

For public-channel snapshots, see [TubeText's YouTube Channel Analytics](https://apify.com/tubetext/youtube-channel-analytics). Public counts are context, not a replacement for either owner dashboard. This example uses no signed-in analytics, live campaign or paid Actor run.
