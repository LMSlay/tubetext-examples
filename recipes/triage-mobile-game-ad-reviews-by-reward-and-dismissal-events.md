# Triage mobile game ad complaints: dismissal, earned reward and paid entitlement are different

A player says an ad opened the Play Store, the game restarted, and a promised bonus disappeared. Another says the ad closed badly but the reward arrived. Treat these as different QA candidates, not one count of "bad ads."

## Start with public app reviews, then investigate the owner-authorized events

The [TubeText App Reviews API output schema](https://apify.com/tubetext/google-play-reviews-ai/output-schema) documents `type`, `status`, `appId`, `rating`, `text`, `date`, `thumbsUp`, `appVersion`, and Google Play developer reply fields. It does not document ad response IDs, SDK versions, devices, billing transactions or reward callbacks. Retain the source/query parameters and retrieval time separately; do not substitute a review date for the time an ad appeared. Use only results actually returned, and keep missing values and error rows explicit.

Categorize review text as a hypothesis. Suggested categories: interruption after refusing an optional offer; misleading dismissal or external redirect; game resume/restart; reward missing or duplicated; ads still appearing after an alleged purchase; general dislike of ads. One review can contain several hypotheses. A reply saying a fix is available is not a confirmed successful retest. Review counts describe the sample, not the proportion of ads, installs or paid players affected.

## Evidence to request from the authorized app team

Prefer a minimal sanitized event trace tied to a test session and app version, with ad format, placement, attempt ID, ad source/response ID when available, offer shown, opt-in or decline, presentation, dismissal gesture and external navigation, app background/resume/restart, reward eligibility, expected item quantity, and durable reward ledger change. Preserve order and timestamps, but do not assume one fixed callback order.

Google's [rewarded ads integration](https://developers.google.com/admob/android/rewarded) distinguishes the earned-reward listener from full-screen content events. For Google-served ads with the documented legacy SDK, the earned callback precedes dismissal; mediated sources can differ. [Server-side verification](https://developers.google.com/admob/android/ssv) is relevant when enabled and must be verified with the provider's documented signature and transaction identity. Do not count a duplicate event as a second reward. Do not require a successful dismissal to infer whether an already verified reward was earned.

The [AdMob rewarded-ad policy](https://support.google.com/admob/answer/7313578) describes offer disclosure, choice and promised rewards, including bundles of multiple ads. The [Google Play ads policy](https://support.google.com/googleplay/android-developer/answer/9857753) distinguishes disruptive placements from permitted opt-in rewarded formats. A reported redirect or long timer alone does not identify a policy violation. Use the actual format and behavior to investigate.

## Static acceptance matrix

All rows below are fictional, independent session traces. Assume a verified optional offer of **two bonus moves** for each completed eligible action, unless stated otherwise. If the game also awards base progression, reconcile that separately.

| Case | Evidence available | Candidate classification |
| --- | --- | --- |
| A | Reward verified, ledger +2 | Reward reconciled; dismissal still needs its own check |
| B | Reward verified, ledger +0 after final reconciliation | Missing grant |
| C | One verified eligibility, ledger +4 | Duplicate or excess grant |
| D | Confirmed stopped before eligible completion, ledger +0 | No reward earned; baseline progression separate |
| E | Ad shown, reward eligibility not recorded | Unknown, not proof of no reward |
| F | Reward verified, ledger unavailable | Grant unobserved |
| G | Attempt to dismiss and external store opens | Dismissal/redirect candidate; independently check reward |
| H | Non-rewarded interstitial, no reward evidence | Not a rewarded-ad completion case |
| I | No ad shown in record | Not shown in trace, or missing presentation evidence |
| J | Verified active ad-removal purchase explicitly covers this placement, yet ad shown | Entitlement mismatch candidate |

For case G, test whether the app resumes the same level and baseline reward without requiring an ad click. For a declined optional reward offer, a complete test trace should show the intended continuation without the declined ad. Reconcile the number of required ads with the disclosed offer; an impression is not an earned bonus. For case J, inspect the purchase type, covered placements and entitlement state; a price quote or public statement about a purchase is not an account transaction. [Google Play Billing](https://developer.android.com/google/play/billing/integrate) separates purchase verification, entitlement delivery and acknowledgment.

Use test ads on an authorized app and test devices when reproducing this workflow; never click production ads to investigate. Keep the original review, hypothesis, evidence, case ID, tested build, and retest result linked. The public review tool is the first evidence layer; owner-authorized app and ad logs supply the second. For example, [Unity Ad Quality's raw data documentation](https://docs.unity.com/en-us/grow/ad-quality/ad-quality-raw-data) describes access-controlled impression-level data for the customer's Android app, not a public competitor feed.

Ten static classification assertions were checked locally with synthetic inputs. No live app, SDK, ad impression, reward, purchase or fix was tested. The matrix is a triage aid, not a finding against any developer or network.
