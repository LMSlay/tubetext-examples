# TestFlight crash feedback vs attached crash reports

**Scenario:** a QA lead sees a crash complaint on the public App Store, four feedback entries in TestFlight, and only two actual crash logs. Did two logs disappear? Did two crashes never happen? These are different questions. This guide uses invented IDs and numbers; it is not a live app investigation.

## Keep three evidence sources separate

1. **Public review sample:** collect visible text, rating, observation date and version (when disclosed). A review mentioning a freeze is a symptom, not a diagnostic crash record or verified count of crashes.
2. **Authorized TestFlight feedback:** the app's team can inspect feedback by version/build, group, OS and device in App Store Connect. Apple's [tester feedback help](https://developer.apple.com/help/app-store-connect/test-a-beta-version/view-tester-feedback/) distinguishes crash and screenshot feedback. It states downloadable crash reports are retained for 120 days and explains that an unresponsive-app crash may have feedback without a crash report in its ZIP. A public invitation link does not turn the feedback into public data.
3. **Build metrics:** Apple's [build status and metrics help](https://developer.apple.com/help/app-store-connect/test-a-beta-version/view-build-status-and-metrics) lists feedback submissions and crash occurrences separately; installations and sessions are different metrics too. Session count is for the previous seven days. Only compare counts whose period, version, device scope and metric definitions are compatible.

Keep private tester comments, emails, screenshots and crash artifacts inside an authorized team workspace. Do not copy identifiers or full logs into a public review export or a competitor analysis.

## Synthetic reconciliation

The QA analyst is already authorized to use the private app records. The following ages are fictional observations relative to the check date, not a promise of exact expiry timestamps.

| Feedback ID | Build | Age | Download evidence | Attachment state |
| --- | --- | ---: | --- | --- |
| F1 | 42 | 8 days | ZIP inspected, crash log present | Present |
| F2 | 42 | 10 days | ZIP inspected, no log; feedback says unresponsive | Absent in retrieved ZIP; consistent with documented exception |
| F3 | 41 | 125 days | Team's authorized archive has the previously acquired log | Archived log available; current download not assumed |
| F4 | 42 | 9 days | Download attempt failed; no bytes inspected | Unknown |
| F1 (re-export) | 42 | 8 days | Same feedback ID and same log | Duplicate observation, not another report |

Report four distinct feedback identities, two available log artifacts (one current ZIP, one prior authorized archive), one inspected ZIP without a log, and one unresolved download. Do not call those four unique crashes or claim a 50% crash capture rate. For new build 42, only F1, F2 and F4 are in scope; do not use build 41's archived log to fill an evidence gap for build 42.

If no authorized archive exists for a feedback item beyond 120 days and a current download is unavailable, retain the feedback record and state that historical attachment availability is unresolved. Do not infer the bytes once existed. A recent missing attachment can have several reasons; narrow to the unresponsive exception only if the actual feedback supports it. If the team cannot access the private record, mark that source unavailable rather than zero.

## Join at issue level, not identity level

Imagine 20 comparable public production reviews from the same app/market/window, four of which mention startup freezes. Show **4/20 captured reviews (20%) mention startup freeze**. Do not merge them with beta feedback or divide by TestFlight installs to calculate a crash rate. A matching symptom can suggest one engineering investigation; it cannot establish one incident, one user, the same root cause or the same build.

For an authorized QA handoff record the app, evidence source, platform, version/build if known, observation time, stable internal feedback or public review reference (kept within its source's permitted scope), symptom category, attachment collection status, and the next reproduction check. Keep missing versions and unavailable artifacts explicit. Use private internal references, not personal details, for escalation.

## Where TubeText fits

[TubeText App Store & Google Play Reviews API](https://apify.com/tubetext/google-play-reviews-ai) documents public-store review text, rating, date, optional app version and an optional summary in its [output schema](https://apify.com/tubetext/google-play-reviews-ai/output-schema). Use it only for the supported public review sample. Version may be absent, public coverage may be incomplete, and the optional AI report is not a crash diagnosis. Use App Store Connect or Xcode with your own authorized access for beta feedback, logs and build metrics. This Actor is not represented as a TestFlight credential, log download or crash diagnosis service.

References: [Apple's ratings and reviews overview](https://developer.apple.com/app-store/ratings-and-reviews/), [view tester feedback](https://developer.apple.com/help/app-store-connect/test-a-beta-version/view-tester-feedback/), [build metrics](https://developer.apple.com/help/app-store-connect/test-a-beta-version/view-build-status-and-metrics), and [TubeText public schema](https://apify.com/tubetext/google-play-reviews-ai/output-schema). Documentation checked December 28, 2026. No product run, private data, or live app test was used.
