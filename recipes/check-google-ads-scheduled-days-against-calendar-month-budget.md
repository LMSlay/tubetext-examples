# Check scheduled advertising days against the calendar-month budget

A change to an ad schedule changes when ads can compete for delivery; it does not necessarily change the monthly budget pacing target. This matters when a team compares results before and after switching a creative to fewer days of the week.

Google Ads' [spending limits help](https://support.google.com/google-ads/answer/10486637?hl=en) describes the current pacing rule for campaigns with ad schedules. For most campaigns with an unchanged average daily budget throughout a full calendar month, the monthly billed-cost ceiling is 30.4 times that budget, even if delivery is restricted to particular days. Daily billed-cost limits typically allow twice the average daily budget. Some campaign types have different daily limits; check the actual budgeting method and account report rather than assuming this rule applies to every campaign.

## Worked example: fictional campaigns

Each runs the full calendar month, with a constant $40 average daily campaign budget, ordinary daily limits, no adjustments or additional campaigns. Imagine the schedule permits either 20 or 8 distinct active days.

| Quantity | 20-day schedule | 8-day schedule |
|---|---:|---:|
| Average daily budget setting | $40 | $40 |
| Calendar-month ceiling | $1,216 | $1,216 |
| Sum of ordinary daily ceilings on active days | $1,600 | $640 |
| Smaller of these two limits | $1,216 | $640 |
| Average per active day needed to reach calendar-month ceiling | $60.80 | $152.00 |

Neither $800 (20 × $40) nor $320 (8 × $40) is the actual monthly ceiling. The 20-day schedule could pace toward $1,216, subject to auctions and delivery. The 8-day schedule cannot reach $1,216 under the ordinary $80 daily limit; $640 is an arithmetic upper bound for those assumptions, not a forecast. Actual spend may be lower in either case.

If the intended full-month ceiling were $800, an unchanged average daily budget of $26.31 would mathematically imply a monthly ceiling of $799.82 after rounding to cents. This example is not a recommendation to change a live budget. Mid-month budget changes and campaign start dates use different calculations; consult the budget report and the applicable calendar days rather than reusing the full-month formula.

Also distinguish account timezone from viewer timezone: Google's [ad scheduling help](https://support.google.com/google-ads/answer/6372656) explains the schedule uses the account's timezone. A window crossing midnight must be represented across two calendar days. Preserve the actual eligible dates rather than assuming a schedule labeled Monday refers to Monday in every market.

## Keep budget and creative evidence separate

Suppose a creative was revised on the same date that a 20-day schedule became an 8-day schedule. Changes in served volume and observed CPA could reflect the new schedule, auction opportunities, budget pressure, or conversion maturity rather than the creative alone.

Record the following for authorized campaign comparisons:

- campaign ID, exact asset revision, schedule in account timezone, actual delivery dates, budget history and billing method;
- the actual reported served and billed costs separately; the upper limit is neither actual spend nor a debit;
- comparable reporting periods, matched conversion action, final attribution maturity, and other simultaneous changes;
- the content-level hook, offer, CTA and changes to the asset, separately from delivery and business outcomes.

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) can structure the content side for public or supplied creative. It cannot determine a competitor's budget, schedule, actual billed cost, or causal creative performance. For the advertiser's own campaigns, reconcile privately authorized account reports before judging whether the creative or a delivery change mattered.

Sources: [Google Ads spending limits](https://support.google.com/google-ads/answer/10486637?hl=en), [ad schedule setup](https://support.google.com/google-ads/answer/6372656), [budget changes](https://support.google.com/google-ads/answer/10487143).

Static arithmetic only, no live campaign, budget change, Actor execution or advertising spend.
