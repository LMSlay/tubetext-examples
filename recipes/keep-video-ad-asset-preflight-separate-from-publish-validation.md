# Keep video ad asset preflight separate from publish validation

When a video ad that previously worked now receives a placement or aspect-ratio error, keep the original file evidence, the selected placement requirements and the platform's actual response separate. Repeating an upload without documenting those differences makes troubleshooting harder.

## 1. Establish the identity of your original export

For a media file you own, store a local checksum and a machine-readable media inspection report. On a system with FFmpeg tools installed:

```bash
sha256sum "export.mp4"
ffprobe -v error -show_streams -show_format -of json "export.mp4" > "export-probe.json"
```

[FFprobe's documentation](https://ffmpeg.org/ffprobe.html) describes the stream and container data it can read. For orientation and aspect ratio, see the [existing display-aspect-ratio example](https://github.com/LMSlay/tubetext-examples/blob/08c1c528d2fd70adb26147385e0c8a5e874b2002/recipes/video-display-aspect-ratio-vs-stored-dimensions.md). The stored frame dimensions are only one part of display geometry. Inspect sample aspect ratio and any rotation or display metadata as well. The average frame-rate field alone does not prove constant frame pacing; a general stream report also does not establish absence of container edit lists.

Keep the hash of each export: two files with the same name can have different bytes, and two differently named files can have identical bytes.

## 2. Record the placement-level requirement actually in scope

The [Meta Instagram Stories engagement video guide](https://business-auth.facebook.com/business/ads-guide/update/video/instagram-story/outcome-engagement) has its own format recommendations and technical requirements. Different placements and objectives may present different choices. Record the exact placement, objective, conversion location, media assignment, configuration, and the applicable official guidance at the time of the observation. A general creative recommendation is not a promise of publish acceptance.

The [TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer/output-schema) provides creative-analysis fields such as hook and shot information; it is not a private Ads Manager validation log or a complete codec/container inspection report. Do not derive an upload validation verdict from a shot description or the presence of a vertical video.

## 3. Keep an attempt history for the account owner

The following fictional rows represent a local troubleshooting record, not real uploads. Hash labels stand in for complete checksums.

| Attempt | Asset hash | Placement/configuration | Local check | Owner-observed platform result |
| --- | --- | --- | --- | --- |
| A, 09:00 | X | Stories / configuration P | Expected display geometry | Accepted |
| B, 14:00 | X | Stories / configuration P | Same report as A | Rejected with a ratio message |
| C, 14:15 | X | Feed / configuration Q | Same report as A | Rejected with a different message |
| D, 14:30 | Y | Stories / configuration P | Changed sample aspect ratio | Rejected |
| E, 14:45 | Z | Unknown | Not inspected | Result unknown |

Only A and B have the same known asset and recorded settings; their inconsistent outcomes warrant further investigation, not a claim that the platform must be faulty. C differs in configuration, D differs in asset, and E lacks enough evidence for a comparison.

Preserve exact error wording privately, account-owner observations and timestamps. If the platform's current requirements appear satisfied but the error remains, the owner can provide the smallest relevant evidence packet to official support, without exposing account IDs, customer data or originals in a public issue. Do not bypass review or falsely report an ad as approved.

This is a static preflight and recordkeeping example. No ad was uploaded, submitted, published or tested against a live review system. The examples do not establish the cause of any actual rejection.
