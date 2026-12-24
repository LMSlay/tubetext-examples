# Track an app-review retest after a claimed fix

A developer reply mentioning a shipped update is useful evidence. It does not prove that the original reviewer can now use the app successfully. Keep a separate issue-follow-up ledger for each platform and release rather than treating every answered review as resolved.

## A real situation

A December 6, 2026 [Google Play review of Oath Below](https://play.google.com/store/apps/details?id=com.oathbelow.game) reported a sharp performance drop on an S24 Ultra during the second level. On December 9 the developer said version 1.0.5 addressed a likely frame-rate recovery problem and requested feedback on that same phone. At the time of this review of the public listing, the displayed conversation did not include a confirmed retest.

There is also a separate platform-availability issue. The developer's [App Store forum report](https://developer.apple.com/forums/thread/860700) describes Android 1.0.4 being available while iOS remained on an older version, breaking cross-platform play according to the developer. The [iOS listing](https://apps.apple.com/us/app/oath-below-dungeon-crawler/id6830392745) subsequently shows 1.0.5 on December 10. That release record is not proof that every previously affected player installed it or that the original Android performance complaint was resolved. These are two separate issue cohorts.

## Maintain a release/retest ledger

Use an internal issue ID, platform, exact app ID, storefront, observation time, the review's actual version when reported (unknown if absent), device/OS only if known, developer-reply date, claimed fix, verified release date, and retest evidence.

| Synthetic case | Release verified? | Follow-up evidence | State |
| --- | --- | --- | --- |
| A | Yes | Same issue, verified linked post-release retest passed | Retest confirmed |
| B | Yes | Different reviewer reports success | Fix claimed; original retest unknown |
| C | Yes | Verified linked post-release retest still fails | Retest still fails |
| D | Yes | No subsequent report observed | Fix claimed; retest unknown |
| E | No | Developer says fix shipped | Release unverified |
| F | Not established | Developer acknowledges report | Acknowledged |
| G | Not established | Original complaint only | Reported |
| H | Yes | Same reviewer reported success **before** the fixed release | Fix claimed; retest unknown |

These eight illustrative records are not real user data or a sample from the game. In the strict rule behind this table, a positive retest must be attributable to the same issue, relevant environment and verified release. A report of success from another user can be stored as supporting evidence, but it cannot close the original issue. A version, date or reviewer-name match alone does not establish a stable identity. A new comment on a similar issue may represent a different incident. Silence and removed/hidden/truncated results remain unknown.

Separate the original review timestamp, subsequent edits, developer reply and observation time. Retain source references in your internal issue workflow, minimize personal data, and never identify a reviewer across accounts or platforms. Do not solicit a higher rating or automate public replies.

## Data sources and limitations

The [Google Play Developer Reply to Reviews API](https://developers.google.com/android-publisher/reply-to-reviews) is an authorized option for your own production app. It exposes recent created or updated text reviews within a rolling week; its [review resource](https://developers.google.com/android-publisher/api-ref/rest/v3/reviews) has a review ID and distinct user and developer modification timestamps. Poll within the documented window, follow pagination, and retain a permitted snapshot; for prior history use the owner's Play Console export. A developer reply alone does not establish user satisfaction. Apple has [authorized reviews scoped to a version](https://developer.apple.com/documentation/appstoreconnectapi/get-v1-appstoreversions-_id_-customerreviews) and a separately managed response. Do not assume the two stores expose identical revision fields.

[TubeText App Reviews API](https://apify.com/tubetext/google-play-reviews-ai) accepts app links or IDs. Its [public output schema](https://apify.com/tubetext/google-play-reviews-ai/output-schema) documents review date, text, rating, app version and developer reply/date (where provided). The published schema does not establish an exported native review ID or separate user-update timestamp. Its [input schema](https://apify.com/tubetext/google-play-reviews-ai/input-schema) describes an incremental mode (`onlyNew`) that remembers previous review IDs internally and can stop at an already delivered review. This is **not** a guaranteed history of edits or changed replies. Use bounded permitted observations as candidates for human review. If reliable tracking is essential, use the owner's authorized stable IDs and timestamps instead.

Keep storefront, language, app ID, review filters, review cap and observation time alongside each export. Do not infer crash rates, installations, retention, recovered customers or revenue from text review counts.

This guide is a static example with fictional retest rows. No Actor, app, support system or store account was run or modified.
