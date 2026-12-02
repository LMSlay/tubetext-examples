# Check the TikTok ad safe zone separately from the video size

A 9:16 export can fit the upload dimensions and still have important text covered by the in-feed interface. For auction in-feed ads, [TikTok's specifications](https://ads.tiktok.com/resources/help/article/tiktok-auction-in-feed-ads?lang=en-GB) say the safe zone depends on the aspect ratio, ad-caption length and additional formats. Use the appropriate template for ads with an anchor. The preview can differ from playback on a specific device.

### Review one export against each placement configuration

| Fictional check using the same vertical export | What the reviewer observes | Decision |
| --- | --- | --- |
| In-feed, short caption, no anchor | The product name and end card remain visible | Pass for this preview only |
| In-feed, longer caption and an anchor | The end-card qualifier disappears behind the overlay | Hold this configuration; move the qualifier and recheck |
| Another device or layout not inspected | No playback evidence | Unverified |

1. Keep the filename or revision, aspect ratio, placement, ad caption, and anchor setting together. The ad caption here is the platform's copy, not subtitles burnt into the video.
2. In the matching template or preview, pause on the hook and the final offer. Check visual qualifiers, logos and other must-read elements, not just whether the file uploads.
3. If the copy or interactive format changes, check that configuration again, even if the video file is identical. Do not infer approval, live-device coverage or performance from a preview.

For an authorized public clip, [TubeText Video Breakdown AI](https://apify.com/tubetext/video-breakdown-ai/output-schema) documents shot timing and on-screen text that can help locate frames to inspect. It does not verify platform overlays or safe-zone compliance. For an unpublished or private asset, inspect the local render and intended preview instead. TubeText Labs maintains the Actor; this is a static example with no upload, Actor run or ad spend.
