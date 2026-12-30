# Separate TikTok Spark Ads authorization windows from public post availability

A creator's public TikTok post can be a useful reference for your creative research. Public visibility does not grant your advertising account permission to promote the post. A campaign preview containing the video is also not evidence that its authorization will cover your planned dates.

TikTok's [Spark Ads creation guide](https://ads.tiktok.com/resources/help/article/spark-ads-creation-guide) describes authorized accounts, creator-provided post codes, and new posts pushed through authorized identities. Its [Smart+ guide](https://ads.tiktok.com/resources/help/article/how-to-create-spark-ads-for-smart-campaigns-on-tiktok-ads-manager) lists creator code durations of 7, 30, 60, or 365 days and explains that some two-creator formats require authorization from both creators. Check the actual valid dates and status in your authorized Ads Manager, not a date guessed from the public post. The [Content Suite workflow](https://ads.tiktok.com/resources/help/article/how-to-use-content-suite-to-create-and-launch-spark-ads) has its own default requested duration; a request is not accepted authorization.

## Static scheduling example

The following are invented records, for educational illustration only. The intended campaign interval is January 1 at 00:00 UTC through January 21 at 00:00 UTC, an exclusive end (20 days). All authorization dates below are hypothetical exact timestamps already confirmed in Ads Manager; the shown windows refer to remaining coverage, not a claim that a creator selected an arbitrary duration.

| Post | Public now? | Platform authorization for this account | Separate written usage rights | Covered days within plan |
|---|---|---|---|---:|
| A | Yes | Valid through Jan 11 00:00 | Covers entire plan | 10 |
| B | Yes | Valid through Jan 25 00:00 | Ends Jan 8 00:00 | 7 |
| C | Yes | Expired Dec 31 00:00 | Covers entire plan | 0 |
| D | Yes | Duet; second creator authorization missing | Incomplete | 0 confirmed |
| E | Yes | Status not supplied | Unknown | Unknown |
| F | Yes | Valid through Jan 25 00:00 | Covers entire plan | 20 |

Assume all verified windows begin before the intended start unless otherwise stated. Calculate the intersection of the planned period, confirmed platform permission, and applicable written usage period:
- `effectiveStart = max(planStart, platformStart, rightsStart)`
- `effectiveEnd = min(planEnd, platformEnd, rightsEnd)`
- `coveredDays = max(0, (effectiveEnd - effectiveStart) / 24h)`

The two known partial windows cover 10/20 and 7/20 days respectively. Only F has a confirmed full planned rights window in this fixture. D has no confirmed coverage because an independently required permission is missing; E is unknown, not an expired code. If a hypothetical planned spend is $50 per day, A's covered time corresponds to $500 of planned budget and B's to $350, not money actually spent or a promised return.

Even a full overlap does not guarantee approval or delivery. If permission is extended, re-evaluate using the new confirmed date, account, and post. [TikTok's code error guidance](https://ads.tiktok.com/resources/help/article/about-spark-ads-code-error-notifications-in-tiktok-ads-manager) distinguishes expiration and unsupported post conditions.

## Keep separate records

1. Creative research: public source URL, stable post ID where available, date observed, hook, angle, offer, CTA, and any claims requiring separate evidence.
2. Authorization: advertising account and authorized identity, post ID, status, confirmed valid start/end in a consistent timezone, whether a second creator is involved. Record status, never an actual creator authorization code, in a shared analyst report.
3. Rights: separate written permission to use the creative, music and any relevant talent or third-party material, account/channel and time scope, expiry, and owner-approved restrictions. A platform code is not proof of every underlying right.
4. Delivery: private campaign approval, actual delivery and spend data if available to the account owner. Do not substitute public likes or post age for those measures.

Before relying on any post, check authorized account ownership, required creator permissions, applicable usage rights, and review status within your own advertising account. Don't promote a competitor's public content merely because its link is accessible.

## Where TubeText fits

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) supports analysis of provided authorized/publicly accessible ad-video URLs, including TikTok links, with hook, persuasion angle, offer, CTA, script, and shot breakdown where available. See the [published input schema](https://apify.com/tubetext/video-ad-analyzer/input-schema). Use the analysis to identify which creative concepts to investigate; never copy a creator's copyrighted asset simply because you analyzed it.

The Actor does not read your private Spark authorization records, generate creator codes, establish underlying rights, or confirm that an ad is approved and delivered. Obtain verified permission/rights records separately from the relevant authorized account and creator agreement.

This is a static hypothetical schedule, not an Actor run, actual ad launch, permission grant, paid result or legal determination. Follow platform terms and use only authorized creative material.
