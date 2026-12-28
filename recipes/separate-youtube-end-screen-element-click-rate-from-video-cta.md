# Separate YouTube end-screen element click rate from a video's call to action

An editor sees "watch the next episode" in the final scene of a competitor video. That establishes a creative idea, not proof that a clickable end-screen element appeared or that viewers clicked it.

[YouTube's end-screen help](https://support.google.com/youtube/answer/6388789) describes interactive elements placed near a video's end, possibly hidden by a viewer or absent on some surfaces. The rendered experience can vary from the editor's design. Videos marked for children cannot show these elements. A visible arrow or spoken request in the media itself is a different kind of evidence.

## Keep two ledgers

- **Creative observation:** for an authorized public or owned source, the [TubeText Video Breakdown AI](https://apify.com/tubetext/video-breakdown-ai) [output schema](https://apify.com/tubetext/video-breakdown-ai/output-schema) documents `cta`, `structure` and `shots` (including on-screen text and spoken words). Record exact video identity, media revision if known, observation time, observed timestamp and wording. Treat AI findings as candidates for human verification. A missing, skipped or error row does not establish absence of a call to action. The public schema does not document owner end-screen impression or click counts.
- **Owner-authorized performance:** in Studio Insights → Engagement look for the end-screen report, or use a previously authorized export of the [channel end-screen report](https://developers.google.com/youtube/reporting/v1/reports/channel_reports#end-screens) (report ID `channel_end_screens_a2`). Retain date window, video ID, element ID and type, disjoint segment dimensions and exact counts. The [reporting metrics](https://developers.google.com/youtube/reporting/v1/reports/metrics#end-screen-metrics) count an impression for each displayed element, not once per video view. End-screen element CTR is clicks divided by those element impressions.

Do not infer a platform element's ID, destination, delivery or conversion from the asset alone. Verify exact element/destination in authorized Studio or preview before assigning the creative observation to a particular element. Keep a changed end-screen configuration in a separate observation window even when the media URL is unchanged. No competitor private analytics are available from the creative analysis.

## Fictional comparison

Suppose A has 10,000 public video views and B has 4,000, observed over the same reporting interval. The owner has also exported these hypothetical, complete and non-overlapping element rows:

| Video | Element type | Displayed element impressions | Element clicks | Element CTR |
| --- | --- | ---: | ---: | ---: |
| A | Next video | 400 | 20 | 5% |
| A | Subscribe | 100 | 10 | 10% |
| B | Next video | 2,000 | 30 | 1.5% |
| C | Next video | 0 | 0 | Undefined |
| D | Next video | 500 | Unavailable | Unknown |
| E | Next video | 500 | 0 | 0% |

For A, aggregate over these two elements only: (20 + 10) / (400 + 100) = **6%**. Do not average 5% and 10% equally; do not divide 30 by 10,000 (0.3%) and label that end-screen CTR. B has more next-video clicks but a lower next-video element CTR than A. A subscribe-element click is not necessarily a subscription; a next-video click is not necessarily a destination view or completed watch. The sum of impressions is not unique viewers.

If the export is incomplete, the combined rate is only for covered rows; do not silently substitute zero for a missing count. Reject duplicates at the declared report grain, negative or malformed counts, and clicks that outnumber impressions in this fixture rather than calculating a misleading rate. Distinguish zero impressions from a positive exposure count with no clicks.

## Decide the next edit

Use the creative ledger for hypotheses about the spoken request, visual placement and time reserved at the end. Compare like-for-like element types and comparable live windows in owner reports. Check element impressions and comparable audience before interpreting changes in click rate. If what viewers were able to click is unknown, inspect actual configuration and device preview rather than redesigning the entire video based on one public view count. Track downstream actions separately using their respective authorized reports. A before/after change isn't a randomized causal estimate.

Documentation checked December 28, 2026. All counts are static illustrative data; no channel analytics, Actor, payment, or live editing test was accessed. No performance guarantee.
