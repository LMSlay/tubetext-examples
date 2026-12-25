# Separate Shorts discovery from qualified long-form watch hours

A channel can gain subscribers from short clips without making equivalent progress toward YouTube Partner Program (YPP) eligibility through long-form watch time. A [creator discussion on December 23, 2026](https://www.reddit.com/r/NewTubers/comments/1yri7mk/weird_problem_subs_but_not_watch_time/) reports this combination. The cause and eventual outcome are not established. A useful diagnosis separates public topic discovery, the channel owner's analytics and the eligibility counters.

## Keep three different records

| Record | Use | Do not infer |
| --- | --- | --- |
| Public Short ID, publication time, view count, duration, likes, comments, optional opening transcript | Identify promising themes among comparable posts | Unique viewers, a subscriber's identity, qualified Shorts views or hours |
| Owner-authorized YouTube Studio Analytics | Check long-form retention, format-level subscribers and audience overlap | Individual cross-format journeys or proof that a Short caused a long-form view |
| Owner's Studio Earn counters | Track progress against the applicable eligibility window | Eligibility from raw public views, instant updates or guaranteed approval |

The [TubeText YouTube Shorts output schema](https://apify.com/tubetext/youtube-shorts-scraper/output-schema) describes public metadata and optional caption text. It is not a connection to another creator's private Studio, and it does not report qualified watch hours, cross-format overlap or private conversion attribution. Use only material you may access and analyze under applicable platform rules. Do not collect viewer identities.

## Define the goal before comparing numbers

As checked on December 25, 2026, [YouTube's YPP overview](https://support.google.com/youtube/answer/72851) describes two alternative advertising eligibility routes: 1,000 subscribers together with 4,000 qualifying hours over 12 months, or 1,000 subscribers together with 10 million qualifying Shorts views over 90 days. Watch time from Shorts Feed playback is excluded from the long-form hours threshold. Other eligibility and review conditions apply.

The [expanded YPP](https://support.google.com/youtube/answer/13429240) describes earlier fan-funding / shopping access in eligible regions: 500 subscribers, three qualifying public uploads in 90 days, and either 3,000 qualifying hours over 12 months or 3 million qualifying Shorts views over 90 days. Do not label that earlier threshold as the advertising route. YouTube also lists changes taking effect February 1, 2027; recheck the applicable rules rather than hard-coding thresholds permanently.

Public plays, engaged plays and qualification counters use different definitions. [Studio content performance](https://support.google.com/youtube/answer/12220281) describes co-view estimates in public counts and the separate eligibility metrics. Do not translate plays into eligible hours or divide them by subscribers as if either metric were a fixed audience count.

## A practical owner-operated experiment

1. Pick a publication-age window (for example, the first seven days) and record comparable Shorts snapshots. A later lifetime total is not a first-seven-day observation. Keep missing observations missing.
2. Group your authorized public samples by a clear topic and opening promise. Select two or three themes worth developing. The optional transcript is caption text and may be incomplete; review the original authorized material before assigning a topic.
3. For each selected theme, record the corresponding long-form video ID. If your channel has the required advanced features, the owner can add a [related video](https://support.google.com/youtube/answer/14075157) in Studio. That link is to eligible content on the same channel; link availability is not evidence of a click.
4. Use owner-authorized Studio reports to compare the long-form videos during identical observation windows: views, retention, watch time, source breakdown and the audience overlap across formats. Keep the Earn counters separate; a difference between two Earn snapshots can also reflect the rolling window or delayed reporting.
5. Compare similar long-form videos without the associated Short where possible. Keep topic, upload age, distribution and the reporting period explicit. An association is not causal proof. Use the next comparable cohort, not a promise of monetization, to decide whether to repeat.

## Illustrative worksheet (fictional)

| Short | Days after posting | Public views | Linked long-form video | Owner-reported qualified hours (channel level) |
| --- | ---: | ---: | --- | ---: |
| A | 7 | 12,000 | L1 | unknown |
| B | 7 | 4,000 | L2 | unknown |
| C | 30 | 24,000 | none | unknown |

A and B can be compared as public topic signals; C needs a genuine age-seven snapshot to join that comparison. Neither 12,000 views nor a hypothetical 2,000 subscribers supplies the Earn counter. If Studio reports 200 qualifying hours, the arithmetic gap against 4,000 is 3,800 hours **at that moment**. It is not a forecast of how many uploads or views are needed.

For a separate fictional private Analytics period, if 100 distinct viewers watched Shorts, 40 watched long-form and 10 watched both, the union is 130 (100 + 40 − 10). The shared group is 10% of the Shorts viewers, not 10% of public Short plays. It provides no direction of travel, no individual identities and no evidence of causal conversion. Use this calculation only when the inputs describe the same scope, time period and viewer definition; do not manufacture overlap from public counts.

## Acceptance checks

- Separate the observed public play count from the eligible metrics.
- Reject unequal-age comparisons unless the required historical observations exist.
- Keep private owner data unavailable to unauthorized analysts.
- Distinguish fan-funding access from advertising eligibility.
- Exclude Shorts Feed hours from the long-form eligibility route.
- Record a missing linked long-form video as unknown or absent, not a failed conversion.
- Only compute audience overlap from compatible authorized counts.
- Do not report observed association as monetization approval, revenue or causal proof.

This is a static worksheet and method, not a live Actor run, channel audit, private analytics integration or assurance of YPP acceptance. No creator account was accessed or changed.
