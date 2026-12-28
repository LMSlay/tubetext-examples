# Why a later Google video ad sequence step can have more impressions

If a Google Ads campaign shows 700 impressions on step one and 900 on step two, don't report a 129% completion rate. This is a reporting-scope question, not proof that a creative performed better or that the sequence is broken.

Google's [sequence setup and reporting documentation](https://support.google.com/google-ads/answer/9172870) explains that exposure to the same video through other campaigns can contribute to progress. Its [sequence overview](https://support.google.com/google-ads/answer/9161595?hl=en-AU) describes the possible progression conditions (impression, viewed or skipped ad), campaign-level targeting, and the requirement for matching targeting when exposure in another campaign contributes to progression.

## Separate creative review from delivery evidence

| Field | Source |
| --- | --- |
| Video, opening hook, offer, CTA and scenes | Exact reviewed public or authorized asset |
| Configured order, entry/transition condition and configuration revision | Authorized campaign's sequence settings and path |
| Step-level impressions, views and clicks | Authorized ad-group reporting for the same reporting window |
| All video ad sequence impressions | Relevant Google Ads metric spanning the sequence and qualifying impressions from other campaigns |
| Number of people completing the sequence | Appropriate authorized completion measurement, not a ratio of impression totals |

Review the exact reporting window and scope. Do not add the combined metric to the campaign-only metric; doing so counts overlapping events twice. If campaign settings or the assets changed during the window, split the analysis at the revision where possible. Google warns that live edits can lead to repeated or skipped steps and affect lift and reporting.

## Fictional reporting worksheet

These numbers are invented; they aren't a TubeText output or a Google Ads export. Assume the two populated metrics have been checked against the same step, time window and compatible definitions.

| Configured step | Video | Campaign impressions | All video ad sequence impressions |
| --- | --- | ---: | ---: |
| 1 | V-A | 700 | 1,100 |
| 2 | V-B | 900 | 1,000 |
| 3 | V-C | 500 | Unknown |

The later campaign count exceeds the first by 200. The first and second combined counts differ from their example campaign counts by 400 and 100 respectively. Those differences are impression counts under the stated assumptions, not distinct people. The third combined count remains unknown, not zero. The 2,100 campaign impressions across the three steps are exposure events, not unique viewers or completed sequences. Neither the arithmetic ratio 900/700 nor 500/700 measures completion.

Check for known reuse of V-A and V-B in other authorized campaigns and the effective transition settings before diagnosing a delivery issue. If the combined metric or matching settings cannot be retrieved, mark the explanation unverified for this campaign. A public archive's dates or creative list cannot supply those metrics.

## Use creative analysis for the right question

[TubeText Video Ad Analyzer output](https://apify.com/tubetext/video-ad-analyzer/output-schema) documents per-ad fields such as creative ID, video URL, hook, angle, offer, CTA, script and shots. Review each eligible asset to identify which message could serve an introductory, evidence or follow-up role. Those are analyst-assigned roles, not observed viewer order. The documented output is not an authorized campaign-report export and cannot establish sequence membership, progression, targeting, spend, completion or lift. Preserve non-success and unmatched rows instead of inventing creative features.

If you already have an asset inventory, review it first; a fresh run may incur the published [Actor charges](https://apify.com/tubetext/video-ad-analyzer/pricing). This is a static example published by TubeText, not a campaign edit, live run, or claim of performance. No ads or private reports were accessed.
