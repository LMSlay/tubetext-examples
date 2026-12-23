# Audit the first brand cue in a video ad without claiming viewer recognition

Creative reviewers often need to compare different cuts of the same ad before sending them to a research team. The first frame with a legible brand or the first audible brand name is useful evidence for an edit. It is not evidence that viewers recognized, remembered, or liked that brand.

## What can be exported

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) accepts video links and supported ad sources. Its [output schema](https://apify.com/tubetext/video-ad-analyzer/output-schema) describes per-ad `status`, `videoUrl`, `durationSeconds`, `hookText`, `shots`, `structure`, `ctaText` and optional spoken transcript. Use these to find candidate moments for review. The public schema does not promise a measured recognition timestamp or a complete inventory of player-generated overlays. Don't count blank fields as negative detections.

The most useful next step is a small review table, not a new universal brand score.

1. Record the exact cut ID, version, video duration and playback source. Keep the experimental stimulus and platform placement separate.
2. Inspect the first candidate brand moment in the original video: distinguish a readable on-screen name or clearly identified logo, an audible name, and ambiguous product packaging.
3. Record the verified time or interval and modality. For an uncertain cue, retain the interval and mark it for review. For no confirmed cue, distinguish complete review from missing footage or unavailable audio.
4. Keep interface-level branding and post-video end screens in their own column. Google Ads can generate interactive elements from campaign assets, including an [automatic end screen](https://support.google.com/google-ads/answer/6335680?hl=en) in eligible app-install campaigns. Those are not necessarily frames inside the supplied video file.
5. If the buyer separately commissions audience testing, join its results by exact stimulus version and test condition, preserving the sample, question and measurement method. Do not substitute a time found in footage for a participant response.

## Worked example (fictional, manually specified)

All rows are invented, not Actor results or customer research. Here we use a fictitious brand, Northstar.

| Stimulus | File length | First verified visual cue in file | First verified spoken brand | Separate placement evidence | Review result |
|---|---:|---|---|---|---|
| A-v1 | 15s | 2.4s, readable Northstar wordmark | 5.0s | Not inspected | First verified file cue: 2.4s, visual |
| A-v2 | 15s | 8.0s, readable end card | 1.2s | Not inspected | First verified file cue: 1.2s, spoken |
| B-v1 | 15s | Ambiguous bottle at 0.5s; name first legible at 9.0s | None in reviewed audio | Not inspected | 9.0s verified; 0.5s remains ambiguous |
| C-v1 | 15s | None in fully reviewed file | None in reviewed audio | Eligible app-ad playback recorded separately: generated branded end screen after file ends | No verified file cue; separate playback cue |
| D-v1 | 15s | Last 5s could not be reviewed | Audio missing | Unknown | Incomplete, not “no brand” |

Four rows have a complete file review; three have a verified in-file brand cue. That is 3/4 **reviewed files**, or 75% of this toy batch. It is not 75% of people recognizing a brand. C-v1's interface cue does not change the file count. D-v1 should not enter the denominator. A-v2 has the earliest verified cue among A/B, despite having the latest first visual cue of the two A variants.

For a real edit decision, leave a separate `recognition_result` field empty until participant data from the matching stimulus is supplied. A reviewer should be able to locate every confirmed observation in the source footage.

## Choosing between analysis and audience testing

A creative teardown can help locate where branding, voice-over and the offer change. In contrast, [Texas A&M University's published campaign report](https://stories.tamu.edu/stories/for-the-good-of-america-texas-ams-message-of-working-together-resounds-in-washington-d-c/) describes using System1 to test an advertisement. Human audience research answers a different question than inspecting a file. [MIRA's product documentation](https://mira.merren.io/product) also distinguishes model predictions from separately collected participant evidence.

Use the table to scope real comparisons, for example whether to compare A-v1 and A-v2 with the same brief and audience. It cannot rank their conversion rates, quantify attention, calculate brand lift, or predict the outcome of an experiment. If you need those measures, use appropriately collected first-party or participant observations and document the comparison conditions.

This is a static review workflow using publicly documented output fields; it is not a feature added to the Actor and no live Actor or ad campaign was executed for the example.
