# Check feed cropping and Reels UI overlap separately before reusing a video ad

If one 9:16 video master is reused across feed and full-screen placements, an uploader may accept it even when part of a product label, price or caption is no longer visible.

In a [November 2026 creator discussion](https://www.reddit.com/r/SocialMediaMarketing/comments/1y1l0dr/text_overlapping_instagrams_reels_ui_on_a_client/), a freelancer reported that an approved organic Reel had a readable title overlapping app controls. The creator tightened their editing process; that is not evidence of a performance loss. A [separate advertiser discussion](https://www.reddit.com/r/FacebookAds/comments/1xygyy0/do_you_still_make_separate_916_and_45_versions_of/) asks whether separate feed and vertical renders are still worth the effort. Participants describe cut-off text and padding, but offer no controlled placement-performance results.

## Two distinct checks

The [Meta Instagram Reels ads guide](https://business-auth.facebook.com/business/ads-guide/update/video/instagram-reels/outcome-engagement) advises leaving 14% at the top, 35% at the bottom and 6% at either side clear of critical elements. That guidance is for ads, not a universal promise for every organic viewer or placement. [TikTok's current in-feed specifications](https://ads.tiktok.com/resources/help/article/tiktok-auction-in-feed-ads) describe distinct templates for caption length, layout, anchors and RTL regions, and note that device-specific display may differ from previews.

**Crop test:** does the intended feed export preserve the complete key element and its context?

**Overlay test:** does the element remain clear of interface controls in the target full-screen placement?

A crop pass cannot prove the overlay passed. And a successful full-screen preview cannot prove the cropped feed version preserved the product. Padding or background extension is a different transform; do not silently label it center crop. Validate the actual output rather than assuming the platform transform.

## Static worked example

Use fictional rectangular annotations from a 1080 × 1920 master, upper-left origin, in pixel coordinates (left, top, right, bottom). A hypothetical same-width center crop to 4:5 keeps rows from y=285 to y=1635. The Meta Reels-ad margin recommendation, rounded inward conservatively to whole pixels for this size, leaves x=65…1015, y=269…1248. These are different tests and not a universal platform mask.

| Element (illustrative) | Rectangle | Feed center-crop | Reels margin |
| --- | --- | --- | --- |
| Opening title | (100,200,980,250) | outside | outside |
| Product demo label | (100,450,980,520) | contained | contained |
| Price near lower edge | (100,1300,980,1400) | contained | outside |
| Text hugging side edge | (20,450,980,520) | contained | outside |
| Unannotated disclaimer | unknown | unknown | unknown |

Containment is a geometry check, not a live visual result. For moving or animated elements, check the interval, including changes in position, text size and timing. An element may be cropped out in one frame even if it fits in another.

## Where shot analysis helps

[TubeText Shot-by-Shot Video Analysis](https://apify.com/tubetext/shot-by-shot-video-analysis) supplies approximate creative evidence such as `start`, `end`, `composition`, `onScreenText`, `spoken` and shot purpose (see [output schema](https://apify.com/tubetext/shot-by-shot-video-analysis/output-schema)). It does not promise structured element bounding boxes, per-frame coverage, actual placement transforms or UI-overlay validation.

Use its shot notes to find time ranges worth reviewing in the original media you own or are permitted to analyze. Make a separate QC table with the exact source version, output version, placement, time range, element type, independently annotated geometry, crop/overlay status, and reviewer decision. If geometry is unavailable, mark it unknown. If the final placement preview does not match the assumed crop or margin, use the actual preview and replace the assumed geometry.

Prioritize missing text that changes what is being offered, such as the exact price, key limitation, required disclosure, or product identification. Resolve these before approving the deliverable. Preview each final placement in the actual campaign configuration and on representative devices. Do not infer conversion lift, client approval or compliance merely from a successful upload or recognized text.

This is an invented coordinate audit, not a media render, campaign launch, Actor run or live platform test. [Current Actor pricing](https://apify.com/tubetext/shot-by-shot-video-analysis/pricing).
