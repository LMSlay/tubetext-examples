# Separate first-time downloader opt-in from the active-device reporting population

A fall in App Store Connect usage totals is worth investigating after an app release. But the App Store Opt-in report and App Usage metrics answer different questions. Dividing daily sessions or crash counts by the first-time downloader opt-in rate does not recover the app's total usage.

Apple's [App Store Opt-in report](https://developer.apple.com/documentation/analytics-reports/app-store-opt-in) describes the share of first-time downloaders who chose diagnostic and usage sharing. [App Usage](https://developer.apple.com/help/app-store-connect-analytics/engagement/app-usage/) covers usage among users who opted in, including users acquired before the observation day. Its active-device counts represent devices with a session, not all customers or first-time downloaders.

## Fictional same-scope daily snapshots

Assume two days have complete, unsuppressed hypothetical aggregate counts with the same device and territory filters.

| Metric | Day A | Day B |
|---|---:|---:|
| First-time downloaders | 1,000 | 1,000 |
| First-time downloaders opting in | 400 | 200 |
| First-time opt-in proportion | 40% | 20% |
| Reported active devices | 300 | 250 |
| Reported sessions | 1,200 | 1,000 |
| Reported sessions per active device | 4.0 | 4.0 |

The reported sessions fell 16.7%, while the sessions-per-active-device ratio remained unchanged in the reported population. Meanwhile, the proportion of new downloaders opting in fell by 20 percentage points. These are observations, not proof of a particular causal explanation.

A spreadsheet that divides sessions by the new-downloader opt-in rate would produce 3,000 and 5,000, apparently implying 66.7% growth. Those are not supported total-session estimates: the consent share of that day's new users is not the participation share of all users who opened the app, and even a matching consent share would not establish equal behavior between consent groups.

## Review-triage checklist

- Preserve the first-time opt-in numerator/denominator as a separate metric from observed sessions and active devices. Do not mix device counts with user counts.
- Keep app version, territory, device type, date, report generation time and population scope with each aggregate. Compare eligible metrics on the same basis.
- Treat zero or missing usage differently. Apple may suppress small rows or entire reports and applies privacy safeguards including statistical noise to detailed reporting. Do not reverse-engineer or fill suppressed user-level data.
- Use review complaints to propose QA investigations, not to infer the missing session or crash population. Check authorized diagnostics, release distribution and reproduction evidence separately.
- If the reported session totals changed but the opt-in cohorts also changed, label the reason unresolved until comparable evidence is available.

For the separate Android review workflow, [TubeText Google Play Reviews](https://apify.com/tubetext/google-play-reviews-ai) documents public rating/text/date/version and optional complaint summaries. It cannot retrieve private Apple usage, infer non-sharing users' activity, or certify a causal release regression.

Further reference: [Apple Analytics Reports API and privacy](https://developer.apple.com/help/app-store-connect-analytics/overview/analytics-reports-api/).

Static illustration only: no private reports accessed, no user data, no app or Actor run.
