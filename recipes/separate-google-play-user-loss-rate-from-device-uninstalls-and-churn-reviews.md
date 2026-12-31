# Separate Google Play user loss from device uninstalls and churn reviews

Comments saying "I uninstalled this app" are useful for finding reasons users are unhappy. They are not a count of unique people who no longer have the app, or of customers who canceled paid subscriptions.

## Use the platform's actual denominator

Google's [Android vitals core value guidance](https://support.google.com/googleplay/android-developer/answer/9844486?hl=en) describes user loss rate as a ratio of people who removed an app from every device to the installed audience with that app on at least one active device. The device activity reference is 30 days. Google states that a rate exceeding 5% may result in a store warning or loss of eligibility for certain surfaces. Verify the official reporting period and applicable app context; a review sample is not the platform's threshold measurement.

[Play Console app statistics](https://support.google.com/googleplay/android-developer/answer/139628?hl=en) distinguishes user and device metrics. Its broader loss counts also account for device deactivation after inactivity. Do not silently mix these exported counts into a particular all-devices uninstall rate when metric definitions differ. Use the loss rate as reported for the matching period, keeping deactivation, reactivation and device updates separate. The number of active installed devices is not the number of people; a device can be active even if its owner has not opened the app recently.

## Synthetic one-period example

Assume an independently supplied observation denominator of 1,000 installed users and 1,200 active installed devices for the period's matching scope. Assume no deactivations, reactivations or repeat uninstall events in this example.

| Observed action | Users | Device removals | Users who removed app from all devices |
| --- | ---: | ---: | ---: |
| Removed only copy | 35 | 35 | 35 |
| Removed one copy but retained another active copy | 45 | 45 | 0 |
| Total | 80 | 80 | 35 |

The modeled all-device loss ratio is 35/1,000 = 3.5%, whereas the device-removal ratio is 80/1,200 ≈ 6.67%. Counting 80 device removals as 80 lost people would produce an incorrect 8% user rate. Comparing the model's 3.5% to Google's 5% reference is illustrative, not a claim that a real app qualifies for every Play surface.

Now suppose 15 out of 100 public written reviews mention uninstalling or leaving. This is a 15% observed theme share. Some writers may describe an intended uninstall rather than one that happened, some may retain another device, and some can be no longer using the app without having removed it. Do not multiply the 15% by installed audience to claim 150 lost users. Conversely, a person who uninstalled may never leave a review.

Google separately describes the daily/monthly-active-user ratio as DAU divided by the users who opened the app in the last 28 days, with an 8% core value reference. That usage ratio is not the complement of user loss. Subscription cancellation, refund and realized lost revenue also require separate authorized commerce data.

## Practical review and retention report

- Keep original feedback, app version when available, date, language, rating and the sample boundary. Tag intent to leave separately from an explicit self-report of removal or cancellation.
- For an app you manage, align authorized Play statistics and review windows, device versus user units, any deactivation rules, and release timing. Record preliminary versus final metrics and missing cohorts.
- Compare public themes and aggregate user loss in separate columns; investigate the reasons and validate a change in a controlled release rather than claiming a causal impact from two matching trends.
- Record actual unique paid-user and refund metrics separately from installations or sentiment. Gross revenue is not customer-level contribution profit.

The [TubeText Google Play Reviews API](https://apify.com/tubetext/google-play-reviews-ai/output-schema) documents public review text, rating, date and app version when supplied. It can support a bounded themes report; it does not provide private active-device/account installation histories, verified subscription cancellations, billing records or actual user loss rate. Optional public install metadata is not the installed-audience denominator. This is a static synthetic illustration, not a live Actor run, app audit or revenue estimate.

Official sources checked 2026-12-31: [Android vitals](https://support.google.com/googleplay/android-developer/answer/9844486?hl=en) and [Play Console statistics definitions](https://support.google.com/googleplay/android-developer/answer/139628?hl=en).
