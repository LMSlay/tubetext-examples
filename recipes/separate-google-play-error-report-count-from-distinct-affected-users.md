# Separate Google Play crash report counts from affected users before prioritizing review themes

An Android release can produce many repeated reports from a small group of devices. A different issue can affect more users while generating fewer reports. Ranking incidents by public complaint volume or simply adding affected-user counts across crash clusters can send a team toward the wrong fix.

## Identify the three different measures

Google's [ErrorCountMetricSet](https://developers.google.com/play/developer/reporting/reference/rest/v1beta1/vitals.errors.counts) describes `errorReportCount` (received error reports) and `distinctUsers` (users represented by those reports, potentially approximate). The required `reportType` dimension distinguishes error types; `issueId`, version code and device dimensions can break down reports further. The affected-user counts are not additive across overlapping slices.

The [query reference](https://developers.google.com/play/developer/reporting/reference/rest/v1beta1/vitals.errors.counts/query) documents daily calendar buckets in Pacific time, optional breakdowns, filtering and pagination. A separate authorized [Crash Rate metric set](https://developers.google.com/play/developer/reporting/reference/rest/v1beta1/vitals.crashrate) normalizes by observed usage; neither an error-report count nor a public review count is that denominator.

The [Play Console crash guidance](https://support.google.com/googleplay/android-developer/answer/9859174) uses grouped crash/ANR reports to investigate incidents. Public reviews are text evidence, not diagnostic traces.

## Synthetic example: rank changes with the question

All figures below refer to one hypothetical app, one Pacific date, one release, and only crash reports. User labels are synthetic and never appear in a real public review export.

| Crash issue | Reports | Affected users | Sampled reviews mentioning a similar symptom |
|---|---:|---:|---:|
| A, startup | 100 | 10 | 18 |
| B, account | 60 | 40 | 5 |
| C, checkout | 20 | 12 | 4 |

A is the largest by report volume. B is the largest by affected users. Neither ranking alone establishes severity, revenue impact or urgency. A reproducible checkout failure could still deserve priority.

Suppose six of A's ten users also experience B, and none of C's twelve experience A or B. The actual hypothetical union is 10 + 40 - 6 + 12 = **56** affected users. Adding the three affected-user counts gives 62, which double-counts six. There are 180 reports in these modeled disjoint issue buckets. If the affected-user overlap is unknown, the exact combined value cannot be recovered from the three counts; for exact sets with these sizes it lies between 40 and 62. For Google’s potentially approximate counts, these are illustrative set bounds, not guaranteed precision.

Do not infer these user intersections or identify users from public reviews. Query the aggregate at the intended supported scope, without the unnecessary issue split, or report separate counts without constructing a false total.

## Release checklist

- Use the same package, calendar day, error type and relevant version. Keep the owner-authorized report query filters identical across comparisons, and retrieve all pages. Do not interpret a missing field or an incomplete page as zero.
- Keep report frequency, affected users, and normalized core vitals distinct. If selecting multiple days, do not sum daily distinct users and label that number unique people.
- Classify a matched public review sample separately. Record app version if present, country/language selection, date window, sort and sample cap. Multiple symptom categories may overlap, and a public review version name is not necessarily the internal version code.
- Investigate candidate symptoms against the owner's actual crash clusters, reproduction steps and fix verification. A review does not reveal the private issue ID or confirm that a particular report came from its author.
- Carry both report volume and affected-user reach into prioritization, with explicit severity and business impact. Do not convert complaint share into a crash rate.

[TubeText Google Play Reviews](https://apify.com/tubetext/google-play-reviews-ai/input-schema) supports public review selection by Google Play app, review cap, sort, language, country and star ratings. Use its public review rows as a separate symptom sample, and review current pricing and optional AI settings before running it. It does not obtain a competitor's private diagnostic counts, join reviewer identities to crash reports or provide the exposure denominator for crash rates.

All figures are original hypothetical arithmetic. No private Play Console data, live Actor or paid run was used.
