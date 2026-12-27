# Review old TikTok Shop videos when a promotion ends

A shoppable video can continue to reach viewers after the price it announces has changed. [A seller discussion in October 2026](https://www.reddit.com/r/TikTokshop/comments/1x615v7/) asked whether to keep prices out of evergreen videos or make separate promotional versions. TikTok Shop's US [discount content guide](https://seller-us.tiktok.com/university/essay?knowledge_id=6083133872424718) recommends reviewing recent 90-day promotional videos and cleaning them up after campaigns. Its [price and discount claims guide](https://seller-us.tiktok.com/university/essay?knowledge_id=6935962194478864) distinguishes eligibility, SKU-specific prices, and time-limited offers. Check the current guidance and any creator notice for your market.

## Build a campaign-end review queue, not a price-only alert

1. From your own authorized video list, record the video ID, linked product, exact product variant if applicable, published date, and promotion ID. Keep a separate evergreen version for future use. Do not assume every video mentioning a product promotes the same sale.
2. Mark the timecoded wording from audio, captions, visible price cards and the post description. Include relative claims such as “today only” even when no numeral appears. Verify the actual video; a missing transcription match does not prove that the price is absent from the frames.
3. In your seller/creator records, check the promotion's actual start/end time and time zone, coupon/rule, qualifying variants, and which shoppers can receive it. Match the product and variant to a current authorized product/checkout observation. Record when the check occurred. The displayed minimum across variants is not necessarily the price a shopper gets.
4. Send expired, contradictory, or unverifiable claims to a human review queue. If expired and still framed as current, follow the platform's instructions for updating, unlinking or taking down the content, as available. Preserve a private audit record. Do not assume a correction in the comments or a generic disclaimer cures a stale claim. Remember older videos that remain active, even after the initial 90-day review.

## Fictional review example

Audit time: 12:30 PM Pacific on December 27. One product, distinct creative IDs and variants:

| Video | Claim / evidence | Current offer | Review state |
| --- | --- | --- | --- |
| V1 | 00:08, today's $12 price on blue | Blue promotion ended at noon; blue now $17 | Expired, action required |
| V2 | 00:04, only $12 for red | Blue $12; red $17 | Variant mismatch |
| V3 | 00:06, 50% off tonight | Seller campaign has ended | Expired even without currency |
| V4 | 00:09, $12 with eligible new-shopper coupon | Blue public $17; coupon eligibility not verified | Unverified, check offer terms |
| V5 | Demonstration only, no price or urgency claim after full manual viewing | Blue $17 | No time-sensitive claim found |

V1 and V3 are explicitly expired; V2 is contradictory, V4 needs evidence, V5 is not flagged by this price review. A price change alone does not establish whether an existing creator video is misleading. Likewise, an offer shown once does not prove it remains valid for every customer.

[TubeText Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer/output-schema) documents offer, transcript, claims and shot-list fields for authorized ad links; use them to find candidate moments, then manually inspect the render. [TubeText TikTok Shop Product Scraper](https://apify.com/tubetext/tiktok-shop-product-scraper/output-schema) documents US public product observations including product ID, lowest SKU price, and variant fields where returned. Neither output is the private promotion schedule, personalized checkout, complete creator video inventory, or an enforcement decision. Start from an authorized inventory, verify eligibility and campaign records yourself, and [check analysis pricing](https://apify.com/tubetext/video-ad-analyzer/pricing) and [product pricing](https://apify.com/tubetext/tiktok-shop-product-scraper/pricing) before any run. This is a paper example; no Actor, content change, or real offer was tested. TubeText Labs maintains the linked tools.
