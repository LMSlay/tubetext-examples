# Separate Google Play user-perceived ANR from freeze review counts

A rising number of comments saying an app is frozen is a useful diagnostic signal, not a measurement of Android's application-not-responding (ANR) rate. Keep public feedback and authorized stability telemetry in different tables.

## Pick the correct stability metric

The [Android vitals ANR definitions](https://developer.android.com/google/play/vitals/anr?authuser=517) distinguish:

- **Any ANR:** daily active device-user units experiencing an ANR of any type.
- **User-perceived ANR:** daily active units experiencing at least one ANR of the currently qualifying input-dispatch timeout type.
- **Multiple ANRs:** daily active units experiencing two or more ANRs, whether or not all of them are user-perceived.

Each rate divides the affected daily units by the corresponding active units. A person using two devices that day can contribute twice; multiple sessions on one device should not be treated as multiple daily users. Counting event instances instead of affected units changes the statistic. Play collects telemetry from opted-in devices within its supported coverage, not all installs.

Google's [technical quality requirements](https://support.google.com/googleplay/android-developer/answer/17492799?hl=en-US-u-mu-fahrenhe) specify a 0.47% overall user-perceived ANR threshold, 8% per phone model and 5% per watch model. General vitals guidance also describes a usual last-28-day evaluation, with potential earlier action for spikes. Verify the platform's reported window and device scope; a single-day example is not an official bad behavior determination, ranking change or threshold evaluation.

## Worked example: one invented day for two phone models

Assume the two models comprise the entire eligible observed cohort that day; the counts below are affected daily units, not event totals.

| Phone model | Daily active units | Any ANR | User-perceived ANR | Multiple ANRs |
| --- | ---: | ---: | ---: | ---: |
| A | 100 | 12 | 9 | 4 |
| B | 9,900 | 48 | 30 | 6 |
| Total | 10,000 | 60 | 39 | 10 |

- Any ANR: 60/10,000 = 0.60%.
- User-perceived ANR: 39/10,000 = 0.39%.
- Multiple ANRs: 10/10,000 = 0.10%.
- Model A's user-perceived rate: 9/100 = 9%; B's is approximately 0.303%.

Overall 0.39% is below the cited overall reference level, while model A's 9% is above the phone-model reference. This is why a fleet average may mask a concentrated device issue. Do not average the two model percentages equally or assume that one day proves Play has applied a visibility penalty.

Separately, assume 20 of 100 written reviews mention freezing, unresponsiveness or hanging. That is a 20% theme share in the chosen text sample. It does not become a 20% ANR rate; some complaints could involve network delays, first-run loading, intentional blocking UI, or other failures outside the currently qualifying ANR type. An ANR may also occur without a written complaint.

## Use the two datasets together without merging their denominators

1. Record the review sample's app ID, dates, country and language selection, sample cap, ratings and version when available. Keep missing hints unknown.
2. Distinguish a reproducible blocked input state from other forms of perceived delay; retain the original wording and exact app/version context rather than assigning a root cause from keywords.
3. For an owned app, inspect authorized Play Console ANR clusters and affected-unit counts for the specific version, Android version and device model, then reproduce the relevant symptom. Compare equivalent evaluation windows before and after a fix; no telemetry does not mean no failures.
4. Report review theme shares and technical rates independently. An equal direction of change is a hypothesis, not proof of causation or recovered customers.

The [TubeText Google Play Reviews API](https://apify.com/tubetext/google-play-reviews-ai/output-schema) publishes public review text, stars, date and app version when supplied. That supports a bounded feedback list, not private foreground ANR type, affected-device telemetry, stack traces or daily active denominators. The actor's optional app-level install field is not the ANR denominator. No actor run or app stability test was performed for this static example.

Sources checked 2026-12-30: [Android vitals metric details](https://support.google.com/googleplay/android-developer/answer/9844486?hl=en), [Android Developers ANRs](https://developer.android.com/google/play/vitals/anr?authuser=517), [Play Console technical quality requirements](https://support.google.com/googleplay/android-developer/answer/17492799?hl=en-US-u-mu-fahrenhe).
