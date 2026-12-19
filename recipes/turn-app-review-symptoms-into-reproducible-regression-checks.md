# Turn app-review symptoms into reproducible regression checks

A review can tell you what failed without telling you why. Convert the symptom into a small test before calling it a known bug, and keep an independent record of whether the fix reached the affected release channel.

## Write one test record

1. Summarize the symptom and source without carrying reviewer names into the engineering ticket. Record store, app version, device or OS, and feature state only when present. Keep unknowns as unknowns.
2. Write one action sequence and the expected output. Add a comparison case that differs by one condition.
3. Label the evidence separately: reported, reproduced, regression test added, fixed build tagged, rolled out and checked. A public reply does not advance those states.
4. Put the exact app version and test evidence in the handoff. A symptom reported during a rollout may apply only to particular variants or accounts; check independent diagnostics before generalizing.

| Synthetic evidence | Next step |
| --- | --- |
| A review after release says blank screen without an app version. | Request or reproduce the missing conditions; don't tag it as a confirmed regression in the latest version. |
| One test reproduces the failure with a feature enabled but not with it disabled. | Keep both as separate cases; record the other known conditions. |
| A regression test is merged and the GitHub release is tagged, but store rollout was not observed. | Mark fixed in the tagged release, Play rollout unverified. |
| Later reviews stop mentioning the symptom while the rollout is small. | Treat silence as inconclusive; check exact exposed versions and diagnostics. |

[DictateKeyboard #124](https://github.com/DevEmperor/DictateKeyboard/issues/124) is a public example: the maintainer captured an app review's symptom; the linked change added a regression test, and [a tagged release](https://github.com/DevEmperor/DictateKeyboard/releases/tag/v5.0.0) lists the fix. A release note is not evidence of installation on the reporter's device.

[TubeText's public app-review input](https://apify.com/tubetext/google-play-reviews-ai/input-schema) can provide source material for triage. This separate worksheet doesn't assume a review exposes a device or a native ID, and an export does not reproduce, fix or verify a rollout. No live test or paid Actor run was performed for the table.
