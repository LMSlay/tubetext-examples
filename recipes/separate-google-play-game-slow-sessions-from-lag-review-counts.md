# Separate Google Play game slow sessions from lag review counts

When players report low FPS, a review can help identify a symptom, but it is not a measurement of the game's frame-time distribution. A game team can compare public written feedback with its own Android vitals data only as separate evidence streams.

## Keep the metric and sampling window explicit

Google Play reports two game slow-session indicators, corresponding to 30 FPS and 20 FPS. For each benchmark, a session qualifies when over one quarter of its measured frames fall below that benchmark. Vitals starts tracking frame rate after the game has run for one minute. The published data comes from observed app surfaces rather than review text. The [Play Console data details](https://support.google.com/googleplay/android-developer/answer/9844486?hl=en) describe collection and coverage limitations; the metric is for games, not the same measurement as non-game UI slow frames. In particular, a short first-minute complaint may not be represented in this frame-rate data.

Do not use the mean FPS alone, the total fraction of bad frames across sessions, or the fraction of reviews mentioning lag in place of slow-session prevalence. Compare the same app version, benchmark, day, supported device scope and available reporting window.

## Invented example

The table contains preclassified slow-frame counts for the measured parts of four sessions, plus a short session with no measured frames. It is not actual Android vitals data.

| Session | Measured frames | Below 30 FPS | Below 20 FPS | Slow at 30? | Slow at 20? |
|---|---:|---:|---:|---|---|
| A | 100 | 25 | 10 | No | No |
| B | 100 | 26 | 20 | Yes | No |
| C | 100 | 50 | 30 | Yes | Yes |
| D | 100 | 10 | 0 | No | No |
| E (40 sec) | Not measured | Unknown | Unknown | Not observed | Not observed |

In this simplified observed sample, the session rate at 30 FPS is 2/4 = 50%, whereas at 20 FPS it is 1/4 = 25%. Exactly 25 of 100 slow frames in session A does not exceed the threshold. Treat E as unmeasured, not a non-slow or slow session. The pooled slow-frame share for 30 FPS is 111/400 = 27.75%, a different number. Do not substitute the example's observed rates for official Play aggregation.

Now imagine 10 written reviews in the same app/version window, of which two describe lag. That 20% is the complaint share of the sample, not of sessions, players or installs. One review might describe connection delay, thermal throttling, input response or an early loading screen. The review alone cannot distinguish the causes or supply a device's FPS.

## Practical workflow

- Preserve the original review text, rating, date, available version, language and sample boundaries.
- Split reports of frame drops, network delay, loading stalls and input latency. Leave ambiguous symptoms uncategorized rather than force a root cause.
- For your own game, compare authorized Play Console data at both thresholds and per-device slices, then reproduce the reported game state in an owned build. Keep missing telemetry and unknown version labels explicit.
- In a before/after report, separate complaint counts from measured session performance. If one improves but the other does not, investigate the different sample and timeframe.

[TubeText Google Play Reviews API](https://apify.com/tubetext/google-play-reviews-ai/output-schema) documents public review text, stars, date and version when available, with selection by language and country described in its [input schema](https://apify.com/tubetext/google-play-reviews-ai/input-schema). You can use that feedback for a bounded qualitative issue list. It does not access private Android vitals, individual frame traces, users' session telemetry or actual installs; public review data cannot diagnose GPU or network bottlenecks. This is a static example, not a game benchmark or paid Actor execution.

Sources checked 2026-12-30: [Android Developers — Slow Sessions](https://developer.android.com/topic/performance/vitals/slow-session) and [Android vitals collection guidance](https://support.google.com/googleplay/android-developer/answer/9844486?hl=en).
