# App Store phased release: 2% rollout does not mean 2% adoption

Day two of an iOS phased release is not a measured install or usage share. Apple's [phased release schedule](https://developer.apple.com/help/app-store-connect/update-your-app/release-a-version-update-in-phases/) applies to eligible automatic updates. People can still download the update manually. The rollout can also be paused. Record the published schedule and the observed version usage as separate data.

| What you want to know | Evidence to use |
| --- | --- |
| Which automatic-update stage is scheduled? | Current phased release state and day in App Store Connect. |
| How often are people using each version in the measured sample? | [App usage metrics](https://developer.apple.com/help/app-store-connect-analytics/engagement/app-usage/) filtered by app version, platform and a common reporting window. Use sessions for a session share. |
| What do written reviews complain about? | Count mentions among written reviews [associated with the version](apple-app-store-reviews-version-vs-date.md). Keep the review denominator separate from usage. |

**Synthetic check:** On day two, Apple’s schedule says 2%. App Analytics shows 120 sessions on 4.2 and 880 on 4.1 in the same iOS slice. Version 4.2 accounts for 12% of the 1,000 *observed sessions in those two versions*, not 12% of users, installs or the eligible auto-update population. If 3 of 10 written reviews for 4.2 mention launch crashes, that's 3 of 10 reviews, not three crashes in 120 sessions or a 30% crash rate. For stability, inspect Apple's separate crash and session metrics by version; for example, compare crashes per 1,000 observed sessions without calling that a percentage of affected users.

Check [Apple's metric definitions](https://developer.apple.com/help/app-store-connect-analytics/reference/metrics-definitions/) before comparing: usage is opt-in, sessions and devices are different units, and insufficient data can hide usage metrics. Missing data does not mean zero usage. Public review exports cannot establish competitor adoption, manual-update share or crash incidence.

Static example only; no account, customer data or Actor run was used.