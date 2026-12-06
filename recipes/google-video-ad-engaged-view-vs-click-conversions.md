# Separate Google video ad engaged-view conversions from click conversions

A competitor's public video can show the hook and the call to action. It cannot tell you how many people clicked, bought, or converted after watching. For your own video campaign, the headline Google Ads **Conversions** number can also include conversions after an eligible view, not just after a click.

## Read the breakdown before writing the creative brief

1. Pick one owned campaign, one conversion action (for example, a completed purchase), and one reporting period. Record its click-through and engaged-view windows and keep them unchanged for the comparison. Wait long enough for the chosen window and normal reporting delay before comparing completed periods.
2. In Google Ads campaign reporting, add **Conversions** and choose **Segment → Conversions → Ad event type**. Google's help distinguishes **Clicks** from **Interactions**, where engaged-view conversions appear. Use this breakdown in the documented video context. Don't relabel every interaction in a mixed-format export as a video view.
3. Keep view-through conversions separate. An impression without an eligible interaction is not the same event as an engaged view. Don't add the headline total to its own segment rows, or mix **All conversions** with **Conversions** as if they were the same metric.
4. Save the source video and a timecode for your hook or CTA observation. Treat this as a creative observation, not an attribution result. For sales, reconcile against your own deduplicated order records. Attribution is not proof the ad caused the sale.

### Static example

| Same period and purchase action | Reported conversions |
| --- | ---: |
| Clicks | 12 |
| Interactions (eligible engaged views in this video-only example) | 5 |
| Headline total, assuming no other segments | 17 |

The creative brief should say **12 click-attributed and 5 engaged-view-attributed purchases**, not “17 purchases from ad clicks.” The 5 aren't extra on top of the 17. If the team needs click conversion rate, use the click-attributed count and the consistently defined click denominator, not all 17.

## Where TubeText fits

[Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) documents a creative breakdown for public videos, including the hook, offer, CTA, script and shots. Use its [documented output](https://apify.com/tubetext/video-ad-analyzer/output-schema) to identify moments to verify in the creative, then use your own Google Ads report for campaign attribution. It does not give you the competitor's private conversions, cost per acquisition, or return on ad spend. An Actor run can incur charges. The table is synthetic; no campaign export, ad, or Actor was run for this guide.

Sources: [Google Ads: Engaged-view conversions](https://support.google.com/google-ads/answer/10048752?hl=en) · [Google Ads: conversion tracking data](https://support.google.com/google-ads/answer/6270625).
