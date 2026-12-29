# Separate Google Play submission approval from public release review windows

A review reporting a crash after an update was *approved* does not necessarily describe that update. For an existing app using managed publishing, approved changes can remain unpublished until the developer releases them. Establish the actual public release boundary before attributing review trends to a new build.

## Keep an independent publishing timeline

Google's [submission activity documentation](https://support.google.com/googleplay/android-developer/answer/17118609?hl=en) describes unique submission IDs and timestamped status history, with records beginning May 1, 2026 and at most one year of retained history. Use the relevant submission to distinguish approval from publication and cancellation or rejection from successful release.

[Managed publishing guidance](https://support.google.com/googleplay/android-developer/answer/9859654?hl=en) describes the separately controlled review and release steps for existing apps. It also lists exceptions, including price and release-note edits and some rollout changes. Internal test tracks have their own rules. Don't use the production submission timestamp to date any of those changes; verify their effective time separately. A submission can contain more than just a binary update.

For your own app, record:

- App ID, submission ID, changed items, intended track and version code/name mapping, where known.
- Submission, approval and actual publishing timestamps with time zone, plus the effective rollout scope and release history.
- Rejected/cancelled submissions separately; preserve the last verified live build.
- Review snapshot time, market and language, original review date and any edit evidence, observed version label and symptom tags.

Keep the release date distinct from the user's install or update time. A published rollout can still be incomplete, and public review dates do not establish when the issue started.

## Worked example: count reviews after the right boundary

Invented UTC timeline for an already-published app with managed publishing enabled:

- Dec 8 10:00: version 2.1 submitted.
- Dec 10 09:00: approved and awaiting release.
- Dec 12 15:00: confirmed production publication; staged rollout begins.

| Review observation | Number of distinct reviews | Version evidence | Interpretation |
|---|---:|---|---|
| Before approval | 5 | 2.0 | Not a new-build cohort |
| After approval but before publication | 3 | 2.0 | Approval-only interval |
| At or after publication | 2 | 2.0 | Old-build reports still arriving |
| At or after publication | 4 | 2.1 | Observed new-build cohort |
| At or after publication | 1 | Missing | Version unresolved; no automatic reassignment |

There are 15 distinct review observations. Using approval as the cutoff would count 10 as post-approval; using production publication counts 7 as post-publication (only 4 have an observed 2.1 label). Neither the 7 nor the 4 is the number of affected installations. A review at exactly the timestamp belongs to the latter interval for this example, but clock granularity, storefront propagation and its version remain separate evidence. If a record is an edit, do not treat it as a new review simply because the edit arrived later.

For a cancelled submission, keep its proposed version out of the confirmed-publication history unless a separate successful release verifies it. If you cannot access the submission or release event, leave the effective date unknown rather than infer it from a public review or announcement.

## Pair a public snapshot with authorized release evidence

[TubeText App Store & Google Play Reviews](https://apify.com/tubetext/google-play-reviews-ai) documents public review rows including date, rating, text and an observed app-version field where available. Collect comparable market/language/sort and sample limits, then join an independently maintained release timeline for your own app. Do not infer numeric build codes from version strings unless an authorized mapping confirms them. The Actor does not establish private submission status, individual installation times, staged delivery or actual rollout exposure. For a peer app, missing release evidence is an explicit limitation, not a reason to assign reviews to an assumed build.

This is a static synthetic example, not live reviews or an actual release. No Play Console changes, Actor runs or installs were performed. Official sources checked 2026-12-29.
