# Diagnose low YouTube CTR by traffic source, not public view count

A title or thumbnail can appear to get worse while its observed performance improves within different traffic sources. Comparing overall click-through rate without impressions and source mix can lead to the wrong next experiment.

[YouTube's CTR and impressions guide](https://support.google.com/youtube/answer/16767369) explains that audience intent differs across surfaces and CTR can change as reach expands. Its [CTR FAQ](https://support.google.com/youtube/answer/7628154) also explains why dividing all video views by thumbnail impressions is not the platform's impression CTR: not every view is attributable to a counted impression.

## Use two separate inputs

**Owner-authorized metrics:** In the video's YouTube Studio [Reach reports](https://support.google.com/youtube/answer/9314355?co=GENIE.Platform%3DDesktop&hl=en), review impressions, views attributable to those impressions or the reported CTR, traffic sources, search terms and suggesting videos where available. Record video ID, date/time window, publication age, format, source definition, export time and exact title/thumbnail revision. Only use source rows for which both numerator and denominator share the same metric scope.

**Public competitor context:** The [TubeText YouTube Channel Analytics API](https://apify.com/tubetext/youtube-channel-analytics) documents channel and recent upload metrics. The [input schema](https://apify.com/tubetext/youtube-channel-analytics/input-schema) supports up to 100 recent uploads; the optional details include publish date, views, likes and comments as available. Use such public information for comparable upload age, topic and packaging hypotheses; it cannot expose a competitor's private impressions, search terms, CTR, recommendation audience or actual conversion. The [output schema](https://apify.com/tubetext/youtube-channel-analytics/output-schema) is not a substitute for YouTube Studio.

Do not mix these datasets to invent a CTR. Record missing metrics as unavailable. If a report only contains rounded CTRs, any numerator reconstructed from them is approximate and must not be represented as an exact count.

## Static example: the mix can reverse the apparent direction

The figures below are fictional, not metrics retrieved from any channel. Assume two comparable observation windows for one video, identical definitions of the registered impression and its attributable view, and only two mutually exclusive sources. Both windows have 10,000 counted impressions.

| Window | Source | Impressions | Attributable views | CTR |
| --- | --- | ---: | ---: | ---: |
| A | Search | 9,000 | 450 | 5.00% |
| A | Browse | 1,000 | 10 | 1.00% |
| B | Search | 1,000 | 60 | 6.00% |
| B | Browse | 9,000 | 108 | 1.20% |

Window A's covered-source CTR = (450 + 10) / (9,000 + 1,000) = **4.60%**.
Window B's covered-source CTR = (60 + 108) / (1,000 + 9,000) = **1.68%**.

Search and Browse CTR both rose, yet the combined CTR fell by 2.92 percentage points because the mix shifted toward Browse, the historically lower-rate source in this example. The arithmetic mean of the two source CTRs is not the aggregate.

For a diagnostic only, weight B's source rates by A's mix: 90% × 6.00% + 10% × 1.20% = **5.52%**. This fixed-weight comparison separates one compositional effect. It is not an observed CTR, causal thumbnail lift, or evidence that distribution is wrong. If a source has no impressions or a missing numerator, the corresponding rate is undefined, and the standardized comparison may be incomplete. Do not force missing sources to zero.

Suppose the owner also recorded 50 external views in week B. They must not be added to the 168 attributable views in the impression CTR numerator. In a real export, sources not included in the table or metrics that overlap need separate reconciliation; label the result as covered sources only rather than claim it is the channel-wide CTR.

## Decide what to test

- If the aggregate changed, first compare source mix and the within-source sample sizes. Do not treat small changes as reliable before enough impressions accumulate.
- Compare comparable content and publication ages. Use search queries and suggestion context in the owner report to identify whether viewers' intent may differ. Public views alone are insufficient for this step.
- Choose a specific title or thumbnail hypothesis. Compare like-for-like evidence and keep the version/change record. A simple before/after is not randomized and cannot prove which change caused a result.
- Check watch duration, satisfaction signals and other appropriate owner metrics alongside CTR so the presentation actually matches the video. Do not optimize for misleading clicks.

No private analytics, Actor, thumbnail experiment or actual channel was accessed for this example. Product and platform documentation checked December 27, 2026; it is a static worksheet method, not a promised uplift or a benchmark.
