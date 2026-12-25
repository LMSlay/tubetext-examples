# Separate game entitlement complaints from publisher-transition failures

**Static review-analysis example, not a migration service.** A player who can play alongside friends on another platform may still need another license and may not be able to carry progression or paid unlocks. A publisher handover can preserve some assets while changing the rules for others. Do not count every complaint about switching systems as a software bug.

## Dated policy examples

- [Arrowhead's Helldivers 2 support article, updated December 24, 2026](https://arrowhead.zendesk.com/hc/en-us/articles/12517679456156-Does-Helldivers-2-have-cross-progression-Can-I-transfer-my-stuff-to-another-account) describes cross-platform multiplayer but no shared purchase or progression entitlement. Linking accounts does not move data, and customer support cannot transfer or merge accounts. The December 5 [player discussion](https://www.reddit.com/r/Helldivers/comments/1ydmsos/can_anyone_help_me/) reports paid and earned unlocks on Xbox and an inability to install the game on PC; the replies identify possible policy limitations, not proof of that account's final state. A conditional statement about buying a second copy is not revenue.
- [Xbox Play Anywhere](https://www.xbox.com/en-us/games/xbox-play-anywhere) is a contrasting policy: eligible digital purchases through Xbox or Windows Store, the appropriate title designation and account are necessary. A title appearing in an app library is not by itself proof of eligibility.
- The [Lost Ark transition notice of December 21, 2026](https://playlostark.com/en-us/news/articles/transition-key-dates) schedules the operator handover for January 17 PT/January 18 UTC, 2027; reopening January 20 is a target, not a verified outcome as of this writing. The announcement distinguishes general entitlement continuity, opt-out exceptions, region-specific currency allocation, and unclaimed gifts. It also describes a separate content update at transition time. Record the actual maintenance completion when known. Never treat an anticipated issue or a change in game content as proof of a failed transfer.

A [Helpshift customer case study](https://www.helpshift.com/customers/kixeye/) reports replacement of an existing support stack at Kixeye within a wider group service agreement. Its savings claims are supplier-reported, not a disclosed invoice or proof that public-review analysis alone delivers the same return.

## Prepare the evidence

[TubeText's Steam Reviews Scraper](https://apify.com/tubetext/steam-reviews-scraper) can be used for permitted public review analysis. Its [output schema](https://apify.com/tubetext/steam-reviews-scraper/output-schema) documents game ID, text, review language and creation date, recommendation, playtime, Steam purchase and free-receipt flags, developer response and current US price. It does not promise account-linked license records, actual amount paid, transaction or regional balances, migration participation, native review-update time or a stable review ID. Do not infer platform of the original purchase from a Steam review; a Steam purchase flag is not a receipt for in-game assets. Review language is not residence or server region.

For each authorized review sample, preserve collection window, observed time, original text and explicit platform/region if stated. Add your own analysis columns; these are not additional Actor output fields:

- entitlement object: base license, paid unlock/content, earned progression, virtual currency, account link or multiplayer access;
- source and destination platform/operator/region, where explicitly reported; otherwise unknown;
- policy source and date; separately record claimed event time, review creation time and collection time;
- status: known policy limitation, migration concern before completion, post-transition discrepancy alleged, outcome confirmed by owner-side evidence, or unknown.

If a review is edited, current text cannot automatically be assigned to its creation date. Without update history, retain the uncertainty. Use approved publisher notices to define policy windows and keep actual transition status separate from planned dates.

## Fictional review fixtures

| ID | Observation (invented) | Policy context | Classification |
|---|---|---|---|
| G1 | Purchased console edition, cannot install PC | Cross-buy unsupported | License policy friction; not a verified install defect |
| G2 | Plays with PC friends, unlocks missing on new PC copy | Cross-play supported, progression not shared | Paid unlock/progression policy friction |
| G3 | PC title appears in library, purchase source unknown | Title and account eligibility unknown | Verify entitlement; do not assume ownership |
| G4 | Before planned operator switch, fears loss of earned rewards | Switch not completed | Pre-transition concern |
| G5 | After verified switch in a hypothetical future, currency missing in original region | Policy permits regional allocation | Post-transition allegation; check destination region in authorized records |
| G6 | Hypothetical post-switch account data absent; opt-out unknown | Opt-out could exclude transfer | Allegation; verify participation, not a confirmed migration defect |
| G7 | Customer-authorized support record confirms eligible paid unlock failed to transfer after completed migration | Same title, operator, account, entitlement and date verified | Confirmed discrepancy in the fictional example |

Counts may be multi-label (G2 is paid unlock and progression). In these seven fictional records, one verified discrepancy comes from the extra authorized support evidence, not from public reviews alone. G4 is not counted as a migration incident. G5 and G6 are unresolved allegations. Do not extrapolate a failure rate without an appropriate denominator of eligible migrated accounts; public reviews are not that denominator.

## Acceptance boundaries

Keep pre-/post-transition cohorts separate, verify actual switch timing before using post cohorts, and reconcile policy versions, purchase channel, entitlement categories and claimed account status. If you only have review text, report the observed complaint theme and uncertainty. For account-level troubleshooting, direct the owner to official support; do not request credentials or private receipts for public analysis. This guide is a static example; no Actor execution, account migration, purchase or support-system integration was performed.
