# Check Apple Podcasts engagement before crediting a transcript change

Adding or correcting a transcript makes an episode easier to read and navigate. It does not turn **Engaged Listeners** into a count of people who opened the transcript.

[Apple Podcasts Connect Analytics](https://podcasters.apple.com/support/5392-listener-analytics) measures playback on Apple Podcasts. Its engaged-listener definition is at least 20 minutes **or** 40% of an episode. Plays, listeners, and average consumption are different metrics. Average consumption is based on playback per device and can exceed 100% with repeat listening; it is not the share of listeners who finished an episode.

## Work through the two checks

1. **Compare the same exposure window and recording.** Use the same number of days since release, the same episode type and comparable lengths. Confirm the episode identity and inspect the public RSS item's `itunes:duration` against the authorized audio. [Apple's Analytics guidance](https://podcasters.apple.com/support/842-best-practices) says it uses that RSS field to calculate consumption. For an Apple Podcasts Connect audio upload, the duration is calculated there.
2. **Measure the action you actually changed.** If you added an excerpt or a transcript link to a page you control, report those page opens or clicks separately when you can measure them. Independently check that people can open the published transcript and find the corrected phrase. Playback engagement alone does not show that the transcript was used. An outbound click to Apple Podcasts is not evidence of a completed play or a subscription.

### Fictional comparison (not dashboard data)

| Episode length | Playback time | Share played | Reaches Apple's stated engagement threshold? |
| --- | ---: | ---: | --- |
| 30 minutes | 14 minutes | 46.7% | Yes, by percentage |
| 60 minutes | 14 minutes | 23.3% | No |
| 60 minutes | 21 minutes | 35% | Yes, by time |

A separate denominator check: 18 minutes of playback is 60% of a published 30-minute duration, but only 30% of a 60-minute recording. That is a reason to inspect the episode metadata before interpreting consumption, not a claim about how Apple will recompute a particular dashboard. For blank metrics, check Apple's [reporting threshold and date filters](https://podcasters.apple.com/support/841-data-requirements) rather than treating hidden data as zero.

## When to generate text

If you own the episode and already have a usable [Apple Podcasts Connect or publisher transcript](https://podcasters.apple.com/support/5316-transcripts-on-apple-podcasts), verify that file first. If you need a new working copy and are authorized to process the recording, [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/output-schema) documents plain and timestamped text fields. Compare the exact episode and recording before reusing any timecodes. The Actor does not provide private Apple Podcasts Analytics or measure native transcript opens. No Actor run, Apple account access, or actual analytics data was used in this example.
