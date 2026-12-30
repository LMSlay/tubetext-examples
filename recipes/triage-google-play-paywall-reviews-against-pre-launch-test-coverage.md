# Triage Google Play paywall reviews against pre-launch test coverage

A green pre-launch report is not proof that a subscriber's purchase, renewal or restore flow works. A negative review is also not a verified billing incident. Put the two snapshots next to each other and check the *specific user journey* before closing a regression.

## 1. Keep three kinds of evidence

- **Public reviews:** package, review date, available app version, market requested, language, exact symptom, and rating. Deduplicate rows by review identity; a missing app version remains unknown. A review is a clue, not a receipt.
- **Pre-launch report:** tested artifact/version, report completion, device/OS/locale, entry point and steps actually reached, and the issue or evidence at that step. A device shown without issues does not establish coverage of every screen.
- **Owner-controlled QA:** reproducible steps in an authorized test environment, with expected/observed outcome, exact build and scenario. Keep real customer billing information out of the review file.

[Google Play's pre-launch report setup](https://support.google.com/googleplay/android-developer/answer/9842757?hl=en) describes crawler customization and limits. Testing devices cannot make purchases and are located in the US. A language choice does not change their location. Some devices or app journeys may be unavailable. The [report interpretation guide](https://support.google.com/googleplay/android-developer/answer/9844487?hl=en-EN) explains device-level stability details; a test-device crash is separate from live crash statistics.

## 2. Example: an apparently clean build

The following data is fictional. Build 420 has a completed report with 8 tested devices and no stability errors. A separate ninth compatible device was unavailable. The report shows the public landing page on eight devices, login on four, the paywall screen on two, and no completed purchase, renewal or restore test.

| Review | Reported version | Reported symptom | Relevant evidence | Route |
| --- | --- | --- | --- | --- |
| R1 | 420 | Paywall screen freezes | Two devices reached the screen, neither reproduced the freeze | Reproduce on reported device and OS |
| R2 | 420 | Paid but premium did not activate | No purchase was exercised | Authorized entitlement QA |
| R3 | 420 | Renewed but subscription disappeared | No renewal was exercised | Authorized renewal QA |
| R4 | 420 | Restore on a new phone fails | No restore was exercised | Authorized restore QA |
| R5 | unknown | Offer unavailable in another country | Test devices located in US | Verify market eligibility and build |
| R6 | 419 | Paywall crashes | Report belongs to 420 only | Verify old build and regression on 420 |

A row for a device that could not be tested is not a pass. Account and locale differences may change which screen appears; capture exact observed steps. Do not infer a purchase outcome from a screenshot of a paywall.

## 3. A simple evidence gate

In the example, the paywall was reached on 2/8 completed devices (25%). Login was reached on 4/8 (50%). Completed purchase coverage in the report was 0/8. The report covered one build; five of the six reviews name a build, four name 420. These fractions describe these fictional evidence sets only. They are **not** production crash rates, purchase failure probabilities, market coverage or the share of affected paying users.

A regression can be marked retested only when the owner supplies evidence that the corresponding scenario was exercised on the intended build under relevant conditions. If it was never reached, label it untested; if it was reached without reproducing the symptom, label it not reproduced under the tested conditions; if the same bug is observed, retain the failure; if the review build is missing, retain that uncertainty. A device unavailable during testing is excluded from the completed-device denominator and kept as a coverage gap.

## 4. Build the public-review input

The [TubeText Google Play Reviews Actor](https://apify.com/tubetext/google-play-reviews-ai) documents public Android reviews by package, country, language, rating, date and available version. Use the [input schema](https://apify.com/tubetext/google-play-reviews-ai/input-schema) to choose a recent bounded batch, preserve the requested scope and set the optional AI report only if needed. Export review rows rather than interpreting a generated report as the complete population. This guide covers Android only; no iOS collection is assumed.

The Actor does not retrieve a developer's private pre-launch reports, purchase tokens, payment records, entitlement state or test sessions. The report side must come from the app owner's authorized records. A new review is not evidence of a new payment or refund, and a public reply does not prove a fix.

**Acceptance checklist:** same package; build preserved where present; report completed; device-unavailable count recorded; entry step checked; scenario-specific evidence separate; no duplicate reviews; no receipt inference from text; no need to place a real purchase; no PII in a shared QA sheet.

This is a static example, not an executed Actor or Play Console test. No app, billing or account was accessed.
