# Check offline engaged-view upload delays before ranking video creatives

Two video ads can generate similar business outcomes but show different attribution totals if one CRM integration delivers offline events after the matching deadline. Waiting for a report to mature does not repair an event that was already uploaded too late.

## Two independent clocks

The [Google Ads engaged-view conversion documentation](https://support.google.com/google-ads/answer/10048752?hl=en), checked 2027-01-01, says the selected conversion-action lookback governs the interval from qualifying ad engagement to conversion. Defaults depend on campaign and conversion type; the documentation lists three days for web/offline imports. For offline conversions and enhanced conversions for leads, Google also requires the event to be uploaded within 14 days of its conversion timestamp. A longer lookback does not extend this upload deadline.

Use UTC-normalized timestamps (retain source time zones), an explicitly recorded action-specific window, and the actual upload attempt/diagnostic records. The following is a hypothetical 30-day window, not a recommendation to change a campaign. The [offline import troubleshooting guide](https://support.google.com/google-ads/answer/13321563?hl=en) explains why matching, invalid input, duplicates and reporting periods can make imported and reported counts differ. Check the currently supported import route: the document flags the June 15, 2026 migration to Data Manager API. No account access or credential use is needed for this static audit.

## Fictional event timing

All rows use the same engagement type and conversion action. Assume engagement already satisfied the qualifying format-specific rule; times below are UTC relative to the same starting instant, at noon.

| Record | Engaged day | CRM conversion day | Upload day | Lookback gate (30 days) | Upload gate (14 days) |
|---|---:|---:|---:|---|---|
| 01 | 0 | 20 | 21 | Within (20) | Within (1) |
| 02 | 0 | 20 | 35 | Within (20) | Too late (15) |
| 03 | 0 | 31 | 32 | Outside (31) | Within (1) |
| 04 | 0 | 10 | 23 | Within (10) | Within (13) |
| 05 | 0 | 10 | unknown | Within (10) | Unknown |

Row 02 cannot be fixed merely by giving the campaign a longer lookback. Row 03 is outside the example lookback even though its upload was prompt. Row 05 is not proof of timely or untimely delivery. Passing both timing gates does not guarantee an attributed conversion: valid consent, matching, deduplication, conversion-action configuration, and the final Ads reporting rules still matter.

## Creative comparison at equal maturity

Assume two campaigns have the same currency, objective, conversion action, window, mature time cohort, attribution configuration and spend. In this fictional controlled example, each has 40 independently recorded CRM outcomes linked to eligible video engagements; every outcome is within the lookback. We know the upload timing for every outcome. For the arithmetic only, assume all timely events match and are attributed exactly once, with no other attribution differences.

| Creative | Spend | CRM outcomes | Timely uploads | Late uploads | Modeled reported EVC | Modeled reported EVC cost |
|---|---:|---:|---:|---:|---:|---:|
| A | 480 | 40 | 36 | 4 | 36 | 13.33 |
| B | 480 | 40 | 24 | 16 | 24 | 20.00 |

The reported metric favors A by 6.67 per attributed EVC. B's timely rate is 60% versus A's 90%, a 30-percentage-point difference. The independent CRM outcome cost is 480/40 = 12 for each in this fixture. The reported gap is entirely a measurement-handling effect under these assumptions, not proof that A is more persuasive. In real data do not mechanically add late events to reported conversions, assign CRM outcomes to an ad without evidence, or treat a raw upload receipt as attribution. These are separate series with different definitions.

## What a creative-data tool provides

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) documents analysis of publicly accessible ad creatives: hook, angle, offer, call to action, script and shot descriptions. [Google Ads Transparency Video](https://apify.com/tubetext/google-ads-transparency-video) documents public creative facts and shown dates. These are useful for classifying eligible authorized creative references, not for recovering a competitor's private advertising stats or CRM records. Public ad observations do not reveal engagements, actual conversion actions, private attribution, upload delays, customer identity, CPA or margin. Analyze only materials you are entitled to use; verify current product pricing and AI-output quality before a run.

For your own advertising, retain the authorized Ads/CRM aggregate or pseudonymous audit records separately, with campaign/ad/action identifiers, interaction time basis, engagement timestamp if legitimately recorded, conversion timestamp, first upload attempt and successful/failed diagnostic status, reporting date and maturity. If engagement-to-conversion linkage is not observable for a CRM outcome, record it as unassigned rather than guessing. Preserve counts for timely/late/unknown and the confirmed platform-reported count. Use an approved data pipeline with frequent uploads; neither extend windows nor upload new events merely to improve a report.

## Static validation checklist

1. Record 01 is within both timing limits.
2. Record 02 is within the selected attribution window but outside the upload timing gate.
3. Increasing the lookback to 60 days does not change record 02's upload lag.
4. Record 03 fails the 30-day lookback even with one-day upload lag.
5. Record 04 is inside both timing limits.
6. Record 05 remains unknown, not a late count or a zero delay.
7. A: 36 + 4 = 40; B: 24 + 16 = 40.
8. A's timely share is 90%; B's is 60%.
9. The difference is 30 percentage points, not 30% of A.
10. Modeled A EVC cost is 480 / 36 = 13.33; B is 480 / 24 = 20.
11. Independent CRM outcome cost is 12 for either campaign in the fixture.
12. With no attributed conversions, CPA is undefined, not zero.
13. Do not add upload rows to reported EVC or to all conversions without considering their overlap.
14. Missing engagement evidence, upload diagnostics, time-zone or action settings mean an inconclusive audit, even for mature cohorts.
15. No private Ads/CRM export, Actor, upload, campaign change or conversion was executed in this walkthrough.

This is a static measurement-quality example, not a claim that an ad tool can validate private attribution or predict performance.
