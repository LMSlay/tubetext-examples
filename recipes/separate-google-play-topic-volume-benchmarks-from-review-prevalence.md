# Separate Google Play topic-volume benchmarks from review prevalence

A topic may have fewer reviews than a competing app and still appear much more often within the app's own written reviews. These statements answer different questions. Neither one measures the proportion of all users affected by a bug.

## Three different denominators

[Google Play's ratings and reviews help](https://support.google.com/googleplay/android-developer/answer/138230?hl=en) describes the private Reviews analysis benchmarks for English-language reviews: topic review volume, topic rating, rating impact and comparisons with apps in the same Play category. Its number comparison describes topic counts relative to the peer reference, not a normalized share of reviews. The platform's rating-impact visualization is a separate metric; do not recreate it from topic averages alone.

Keep the following independent:

| Measure | Denominator |
| --- | --- |
| Topic volume ratio | Peer reference count for that topic in a compatible report |
| Observed topic prevalence | Eligible written reviews in your own consistently labeled sample |
| Observed negative-topic prevalence | Eligible written reviews in your own sample; numerator is both topic-matched and negative |
| Affected-user rate | Independently observed eligible users from an authorized operational dataset, not written reviews |

A topic can be positive, neutral or negative. A single review can discuss multiple issues in an independently labeled sample. Keep a stable labeling rule and a distinct review key where available.

## Fictional example: matched period and complete sample

Assume all reviews below are English-language written reviews in the same period, labeled using an identical, manually checked rule. B is a single fictional comparison app, not Google's actual private peer group.

| Evidence | App A | App B |
| --- | ---: | ---: |
| Eligible written reviews | 400 | 2,000 |
| Reviews mentioning stability | 100 | 200 |
| Negative reviews mentioning stability (1–2 stars) | 60 | 80 |
| Average rating among stability mentions | 2.4 | 3.2 |
| Stability mention share | 25% | 10% |
| Negative stability share | 15% | 4% |
| Negative share among stability mentions | 60% | 40% |

A has just 0.5 times B's stability-topic volume (100 / 200). Yet its mention share is 2.5 times B's (25% / 10%), and its negative stability share is 3.75 times B's (15% / 4%). A smaller absolute count therefore does not establish a smaller relative problem. A maintainer still needs device/version logs and reproduction evidence before filing one specific root cause.

If A's independently labeled sample has 100 stability mentions and 50 speed mentions, with 20 reviews mentioning both, the union contains 130 distinct reviews, not 150. That is 32.5% of the 400 reviews, not 37.5%. Do not assume Google's own topic classification or weighting matches this synthetic set.

## Use public review evidence appropriately

For an authorized public-review export, record package ID, language and store scope, date window, sort, retrieval timestamp, any cap, stable review key where present, star score and source text. See the [public-review CSV workflow](google-play-competitor-reviews-csv.md) for sample extraction and row-type handling. [TubeText Google Play Reviews Scraper](https://apify.com/tubetext/google-play-reviews-ai) is designed for public review collection for specified apps; check its current input and output definitions, actual coverage and price before use. It does not retrieve competitors' private Reviews analysis reports or Android vitals.

If your comparison denominator includes only a capped or incomplete sample, label the result a sample share and do not claim full-app prevalence. If the peer reference is an aggregate topic count but no matching total-review denominator is accessible, the peer topic share is unknown. Preserve the peer scope: [Play Console peer benchmark groups](https://support.google.com/googleplay/android-developer/answer/10771707?hl=en) describes how peer aggregates protect other developers' sensitive metrics. Do not attempt to reconstruct hidden individual app metrics from private aggregates.

For zero complete eligible reviews, the share is undefined, not 0%. If the sample never arrived or the language scope is unknown, mark it unknown. Keep the publicly displayed, potentially weighted rating separate from the arithmetic mean in a particular review sample.

This is a static educational comparison with invented data. No live Actor, Play Console, account, review or telemetry dataset was accessed or modified. Public reviews support prioritization hypotheses, not the vendor's private benchmark formula, actual crash incidence or causal proof.
