# Verify a Google Play staged rollout halt without mistaking reviews for installs

The question after a halt is not whether comments stopped. It is **whether the affected build is still going to additional users** and what to do for users who already installed it. [Google Play's staged rollout documentation](https://support.google.com/googleplay/android-developer/answer/6346149) says a halt stops additional users from receiving that staged release, but people who already received it stay on that version. This checklist is for an in-progress staged update, not a rollback plan for a fully rolled-out release.

## Record three separate facts

| Question | Evidence to keep | What it does not establish |
| --- | --- | --- |
| Did we halt the intended release? | Owner's Play Console: exact release and track, version code, halt state and UTC timestamp. Check other tracks separately if they also carry that build. | When each person installed or whether anyone's app was downgraded. |
| Are installed copies still affected? | For your app, check [version adoption](https://support.google.com/googleplay/android-developer/answer/16387982), [version-specific vitals](https://developer.android.com/topic/performance/vitals) and a reproducible symptom on the affected build. Note reporting windows and data delay. | That a rise in public complaints represents new installs. |
| Are there new public symptoms to investigate? | Record app identifier, source, export time, recorded review version and exact symptom. Keep missing versions and ambiguous display-version matches separate. | Rollout state, eligibility, or the internal build code when only a display version is present. |

A handoff works best with a separate next action for each fact. If the halt is confirmed but the affected installed population still cannot sign in, keep that incident open. If telemetry points to a different version or track, investigate that separately. Do not declare the halt failed or resume rollout based on review timing alone.

## Three fictional checks

1. **After the halt, a user gives a new login complaint on the affected version.** Add the symptom to the existing incident and check reproduction. The user could have installed before the halt.
2. **A store listing mentions the new version while one phone cannot update.** Record the store view and the phone's installed version separately. The listing alone is not an offer to that device. Verify the track and device/account eligibility using owner evidence before assigning a cause.
3. **No complaints are visible in the most recent public export.** Record the window, cap and whether old rows were excluded. Verify the halt independently in Console. Silence is not recovery or proof of no installs.

[TubeText's public Google Play review output](https://apify.com/tubetext/google-play-reviews-ai/output-schema) lists a nullable app version. A public sample helps locate comments and compare symptoms, including for apps you don't manage. It does not expose your rollout control, the number of installs, or a verified internal version code. For an app you manage, [Google's owner-side reviews API](https://developers.google.com/android-publisher/api-ref/rest/v3/reviews) documents an optional installed version code as recorded with a review; it still does not tell you when the user received the update. Static example only; no live run or release change.
