# Separate Google Play listing click intent from completed actions

A store listing can attract more button clicks without acquiring more users. When a marketing or ASO team compares performance before and after a listing revision, distinguish the action requested from the action completed. Keep public review themes in a separate quality report.

## Identify the report and action first

Google's [store listing performance documentation](https://support.google.com/googleplay/android-developer/answer/9859173) describes the mid-2026 move to intent-based reporting. A click on Install, Open or Pre-register is now distinct from the resulting action. The broader Grow users overview also covers acquisitions from surfaces beyond the listing; use the listing-specific completed-acquisition metric when comparing like with like. New and returning users and the selected traffic source are important dimensions. The same help page describes different export generations, so verify the actual field names and report version instead of assuming a CSV labeled conversion contains the new metric.

## Synthetic example: two listing observation windows

The following counts are invented, not a Play Console export or experiment. Each window has 1,000 distinct listing visitors in an explicitly matched synthetic population. The three click cohorts are disjoint for this example only; successful actions come from their corresponding cohort during the observation window.

| Metric | Window A | Window B |
|---|---:|---:|
| Listing visitors | 1,000 | 1,000 |
| People clicking Install | 200 | 240 |
| People clicking Open | 100 | 20 |
| People clicking Pre-register | 0 | 0 |
| People clicking any button | 300 | 260 |
| Completed listing acquisitions | 120 | 180 |
| Completed opening users (fixture definition) | 80 | 16 |
| Any-button click rate | 30% | 26% |
| Completed acquisitions / all fixture visitors | 12% | 18% |
| Completed acquisitions / Install click cohort | 60% | 75% |

The any-button click rate falls by four percentage points, yet completed acquisitions grow by 50%. A report that labels all 300 or 260 clicks as acquisitions would reverse the apparent growth. The actual Play Console denominator for store listing acquisition conversion may exclude users who already have the app. The 12%/18% ratios above are explicitly **fixture-only**, not that official metric.

The 60%/75% completion ratios are defensible here only because the fixture supplies matched people and follow-up outcomes. Dividing aggregate report totals from separate sources or calendar intervals is not proof that a specific click completed. An install may complete after the interval or appear via a different eligible surface.

A third hypothetical window illustrates the overlap problem. If 130 people click Install, 70 click Open, and 20 people do both, the distinct any-button population is 180, not 200. On a 1,000-person matched visitor base, the fixture click rate is 18%, not 20%. Real aggregate counts alone do not reveal this overlap; do not force cross-action totals to reconcile by adding unique-user buckets.

Pre-register clicks should also remain separate from actual registrations and later launch installations. Google's [pre-registration help](https://support.google.com/googleplay/android-developer/answer/9859047) describes launch notifications and eligible automatic installations; neither is a guarantee that every earlier click will become an installation.

## Acceptance checks before reporting a change

- [ ] Record package, report generation, observation dates, source and listing revision.
- [ ] Match the eligible visitor population and acquisition state.
- [ ] Keep Install, Open and Pre-register click metrics separate.
- [ ] Use the report's distinct all-button numerator rather than summing overlapping unique cohorts.
- [ ] Do not compare a legacy successful-acquisition rate with a current intent-based CTR as if they were unchanged.
- [ ] Separate completed acquisitions from completed opens and registrations.
- [ ] Separate first-time and returning acquired users where available.
- [ ] Exclude broader Store surfaces from listing-only comparisons.
- [ ] Distinguish user acquisitions from device acquisitions.
- [ ] Do not call unrelated aggregate outcome/click division a linked completion rate.
- [ ] Preserve unknown or suppressed dimensions; missing is not zero.
- [ ] Track public review language, version and date separately.
- [ ] Do not attribute a review to a particular click or claim revenue from click volume.

The [Play Console statistics guide](https://support.google.com/googleplay/android-developer/answer/139628) is useful for checking outcome definitions. For a separate voice-of-customer analysis, [TubeText Google Play Reviews](https://apify.com/tubetext/google-play-reviews-ai) provides public review records such as text, rating, dates, version and developer reply when available. It does not retrieve private Play Console click or acquisition logs, person-level linkage, or buyer revenue. Compare aggregate quality trends only after matching the reporting scope, and do not treat public grievances as evidence of why a particular visitor failed to install.

This is a static worked example. No real Play Console export, Actor, advertising spend, A/B test, or paid customer result was generated.
