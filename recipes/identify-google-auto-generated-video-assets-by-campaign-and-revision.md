# Identify Google auto-generated video assets by campaign and revision

A creative teardown can tell you what a video says. It cannot reliably tell you whether an advertiser made that video, whether Google generated it, or whether the version you see was the one that actually served during an earlier reporting period.

This matters when a creative team compares its original ads with platform-generated variations.

## Check the campaign before interpreting Source

Google's [auto-generated video ads documentation](https://support.google.com/google-ads/answer/16430641?hl=en) describes different controls and reporting surfaces:

| Campaign | Generation control level | Where to look |
| --- | --- | --- |
| Performance Max | Asset group; uploading your own videos disables this generation | Asset group details; generated videos are marked `Automatically created` |
| Demand Gen | Ad-level setting | Assets report preview; generated videos have the source label `Advertiser` |
| App campaigns | Ad group; uploading your own videos disables this generation | Generated videos are not visible there |
| Video action, views, or reach | The specific feature described in this help article is not supported | Do not infer provenance from that feature |

A source value alone is insufficient across these campaign types. For example, an `Advertiser` label in Demand Gen does not establish that the video was manually produced. Separately, Google's [Performance Max asset group guide](https://support.google.com/google-ads/answer/10724748?hl=en) describes automated resizing of already supplied videos. A portrait adaptation is not necessarily a newly authored script or the same feature as generation from image and text assets.

## Keep separate creative and provenance records

For an account you are authorized to inspect, retain campaign type, campaign/ad/asset group identifier, asset identifier, creation evidence, literal source label, preview when available, input text/image revision, observed date, and period-specific performance exports. For each video, keep the observed angle, offer, on-screen text, hook and CTA in a separate analysis table.

Google documents that changes or deletions to original assets can remove the dependent generated video and lead to a new version based on the updated inputs. Save evidence before reviewing historical performance. Do not substitute a current preview for a prior version that is no longer visible. No asset changes are required to do this audit.

## Example: six inventory records

The following records are fictional.

| Record | Campaign | Literal source | Other evidence | Classification |
| --- | --- | --- | --- | --- |
| A | PMax | Advertiser | Owner's dated upload record | Owner-supplied |
| B | PMax | Automatically created | Preview, asset g12, source image v1 | Platform-generated |
| C | Demand Gen | Advertiser | Owner-confirmed generated preview, g21 | Platform-generated |
| D | Demand Gen | Advertiser | No creation record | Unknown |
| E | App | unavailable | No generated-video preview available in reporting | Unknown |
| F | PMax | Advertiser | Owner video plus documented platform resize | Owner-supplied with adaptation |

Four rows have corroborated provenance: two generated (B/C), two owner-supplied (A/F), including one adapted. Two remain unknown. A global source-label filter selects only B as generated, missing C; it would also wrongly imply D is owner-created. These are inventory counts, not impression shares or numbers of independent creative concepts.

For B, suppose last week's export refers to g12 (image v1) and this week's preview is g13 (image v2). Keep both dated records. If g12's preview is missing, label its content unavailable. Only analyze g13 as g13, not as evidence about g12.

| Asset revision | Period | Impressions (fictional) | Video evidence |
| --- | --- | ---: | --- |
| g12 | Week 1 | 1,200 | Missing original video |
| g13 | Week 2 | 800 | Current preview |

The two revisions have 2,000 combined recorded impressions in this illustration, but only 800 are linked to the currently analyzable revision. That is 40% of those impressions, not 40% of a real campaign or proof of a new hook's performance. Do not allocate the remaining 1,200 to a guessed script.

## Where TubeText fits

The [TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) documents an analysis of accessible video creative: hook, angle, offer, CTA, transcript, and shot details. The [input schema](https://apify.com/tubetext/video-ad-analyzer/input-schema) accepts video URLs, or compatible authorized datasets. Use only accessible reference material you are authorized to analyze, and join the result by a retained asset/version reference.

This analyzer doesn't retrieve private Google Ads creation logs, generated-preview visibility, historical served revisions, performance reports or internal attribution. It also cannot prove that a video was AI-generated based on its visual style. For public competitor ads, those fields should be marked unknown unless there is separately verified evidence.

**Acceptance:** campaign type known; literal source preserved; provenance not inferred from style; generated vs resized distinguished; creation evidence dated; previous missing previews retained; version-specific performance kept separate; unknowns not counted as negatives.

This is a static workflow with fictional numbers, not a live campaign test, Actor run, or performance claim.
