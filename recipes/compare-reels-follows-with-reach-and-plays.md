# Compare follows per Reel without confusing viewers and views

A short Reel can attract many repeated plays without producing more followers. If the objective is gaining followers, keep the actual follows attributed to each Reel distinct from its public engagement and the account's overall follower balance.

## Use the actual owner metrics

[Instagram's Reel Insights help](https://srt.facebook.com/help/instagram/202865988324236) distinguishes starts or replays from estimated unique accounts shown the Reel, and reports follows associated with viewing that Reel. These definitions are not interchangeable with a count of all followers on the account. The [account Insights help](https://srt.facebook.com/help/instagram/788388387972460/) includes overall follower changes and notes that some metrics are estimated or may be unavailable.

In an authorized export, retain the exact Reel ID, duration and format, publication time, measurement time, metric name and definition, distribution state and source. Compare the same observation age and reporting definition. If one Reel is boosted or expands from trial to general sharing while another does not, report that difference. See the [Trial Reels guide](https://about.fb.com/news/2024/12/trial-reels-try-content-non-followers-first-see-what-perfoms-best/) and the [existing checklist for views around sharing](report-instagram-trial-reel-views-around-public-sharing.md).

Calculate separate descriptive metrics when the corresponding owner values exist:

- Follows per 1,000 unique viewers = attributed follows / unique viewers × 1,000.
- Follows per 1,000 views = attributed follows / views × 1,000.

The first uses all estimated unique viewers, not just people who weren't already followers. The second includes repeat starts and is not a probability that an individual person followed. Neither is an experimental estimate of incremental follows. A missing numerator or denominator is unknown; don't substitute the account's net follower gain or a public view count from a different time.

## Synthetic two-Reel example

Both fictional records use the same creator's authorized Reel Insights at an identical post age, with the same reporting and distribution scope. These counts are invented to illustrate why the denominator matters.

| Reel | Duration | Views | Unique viewers | Attributed follows | Follows/1,000 views | Follows/1,000 viewers |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| A | 12 seconds | 2,400 | 600 | 12 | 5 | 20 |
| B | 50 seconds | 1,200 | 1,000 | 15 | 12.5 | 15 |

The short Reel has twice the plays, but fewer follows. B leads by follows per play and absolute follows; A leads by follows per unique viewer. The difference between its views and viewers is not an exact count of replays, because a viewer may have seen the video without playing it. No metric shows that shortening caused the result.

If the account's follower total moves from 600 to 609 over the same period, the net change is nine. That does not invalidate the individual figures, and it cannot allocate nine followers to these Reels: other posts, unfollows and attribution rules may matter. Do not add different Reels' unique viewer counts to estimate a unique account-wide audience unless you have an explicitly deduplicated aggregate from an authorized source.

## Plan the next creative comparison

1. Select authorized original footage from comparable subjects. Define the goal (e.g. recorded follows per eligible 1,000 viewers at 72 hours) before comparing.
2. Keep duration stable while comparing opening treatments. Then keep the chosen opening type and subject criteria stable when exploring duration. Log actual edits and distribution context rather than assuming two similar-looking videos are identical.
3. Use multiple comparable observations and report sample size and uncertainty; ordinary Reel publication and Trial Reels are not guaranteed random assignment. Preserve weak as well as successful posts. An experiment that changes both headline and length cannot isolate either factor.
4. Use the [Video Breakdown AI schema](https://apify.com/tubetext/video-breakdown-ai/output-schema) to describe openings, pacing and shots of supported, authorized videos. Public [Instagram Reels Transcript output](https://apify.com/tubetext/instagram-reels-transcript/output-schema) may contain play counts for some profile inputs. Neither source supplies the private attributed follows, unique viewer denominators or actual retention needed for this comparison.

Static worked example only. No creator account, media, private insights, campaign or Actor was accessed or run. Use the actual available metric definitions; no specific length or format is guaranteed to increase followers or sales.
