# Separate Android UI frozen frames from Google Play freeze reviews

A review saying “the screen freezes” is a useful clue, but it cannot tell you whether a UI frame took 800 ms to render, input handling failed, a server response stalled, or something else happened. Keep the public feedback and measured rendering evidence separate.

The [Android vitals slow rendering documentation](https://developer.android.com/google/play/vitals/render) (updated December 16, 2026) describes UI frames exceeding 16 ms and frozen frames exceeding 700 ms. The tracking covers user-visible screens rendered by the Android UI toolkit, including Compose and Views. Apps using other rendering systems may not have those statistics. The [Android rendering diagnosis guide](https://developer.android.com/topic/performance/issues/render) distinguishes these frame delays from ANRs, which are determined by responsiveness conditions, not by review wording or one frame time alone.

## Fictional frame trace, not Play Console telemetry

For an authorized local frame sample, assign each measured duration to one exclusive bucket: at most 16 ms; above 16 through 700 ms; over 700 ms. A frozen frame also exceeds 16 ms, so do not sum overlapping counters as if they were exclusive.

| Screen/build | Total measured frames | 16 < duration ≤ 700 ms | Duration > 700 ms |
| --- | ---: | ---: | ---: |
| A, browsing | 1,000 | 90 | 10 |
| B, checkout | 100 | 8 | 2 |
| C, custom game surface | Unavailable | Unknown | Unknown |

For A, 100/1,000 = 10% exceed 16 ms; 10/1,000 = 1% exceed 700 ms. For B the same calculations give 10/100 = 10% and 2/100 = 2%. Equal broad slow-frame shares conceal different severe delays. Across A and B, 110/1,100 = 10% exceed 16 ms and 12/1,100 ≈ 1.09% exceed 700 ms. Do not treat these local frame-sample calculations as the console's user or session rates, or treat C as an observed zero.

Now assume a 40-review written sample that contains six complaints about freezing. The complaint share is 15% of that sample; it is not 15% of any of those measured frame counts, sessions or users.

## How to use the evidence

- Keep the app ID, observed review window, review language and available version. Tag precise symptoms such as scroll stutter, transition stall, network waiting or blocked input; keep ambiguous descriptions unknown.
- For your owned application, compare matching build/device and screen conditions using authorized Android vitals or local instrumentation. Preserve the metric and denominator exactly as reported; do not combine local frame traces with production users.
- If the relevant surface uses OpenGL, Vulkan or a game engine rather than the Android UI toolkit, inspect the applicable game-specific evidence instead of entering zero for unavailable View rendering metrics. See [game slow-session versus lag review counts](separate-google-play-game-slow-sessions-from-lag-review-counts.md).
- If a report concerns input responsiveness or an ANR, consider [the separate ANR metric](separate-google-play-user-perceived-anr-from-freeze-review-counts.md). A brief frame freeze is not by itself proof of an ANR.
- Review a fix with reproducible screen transitions and a matched data window; the disappearance of a complaint type in a small review sample is not proof that rendering performance improved.

The [TubeText Google Play Reviews API](https://apify.com/tubetext/google-play-reviews-ai/output-schema) documents public review text, rating, date and version when available. Use those records for a qualitative shortlist. They do not provide private Android vitals, actual per-frame timings, user totals or root-cause verification for a competitor.

All frame counts, reviews and calculations are synthetic. No Actor, Android instrumentation or app-owner telemetry was run or accessed.
