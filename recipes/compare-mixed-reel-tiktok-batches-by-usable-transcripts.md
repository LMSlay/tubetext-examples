# Compare a mixed Reel and TikTok batch by usable transcripts, not submitted links

A single mixed-video job may be convenient; separate platform-specific jobs may have a different event cost or accept a different kind of input. For a buyer who already has a library of clips they are permitted to process, compare the exact workflow rather than a headline price per thousand links.

## 1. Freeze the input and the acceptance rule

Use the same fixed collection of authorized videos for both routes. Assign each one an internal key and record platform, video identity, length, requested language, timestamp requirement and whether native captions are acceptable. Count duplicates once for the coverage denominator, while recording any duplicate charge separately.

The [TubeText TikTok input](https://apify.com/tubetext/tiktok-transcript/input-schema) supports individual video/share links and a dataset, with AI modes `missing`, `all` and `off`; the [Reels input](https://apify.com/tubetext/instagram-reels-transcript/input-schema) supports direct Reel/share links, profiles and datasets. They are separate Actors. For contrast, [this mixed-platform Actor's input definition](https://apify.com/joshcompanion/instagram-tiktok-transcript-scraper/input-schema) accepts up to 2,000 individual videos from multiple platforms (including TikTok `vm.tiktok.com`), but does not document profile or playlist inputs. It excludes general share links, so do not infer support for every short-link format.

Keep profile discovery and already-known URLs in separate comparisons. Discovering the input list is a different task from transcribing it.

## 2. Reconcile delivery and metered charges independently

[TubeText TikTok output](https://apify.com/tubetext/tiktok-transcript/output-schema) documents `status`, `videoId`, `durationSeconds`, `source`, language and transcript text. The [Reels output](https://apify.com/tubetext/instagram-reels-transcript/output-schema) documents transcript and timestamp data and result states. Record unique usable rows separately from returned rows, billed events and errors. A returned transcript is not usable for a timestamp-required workflow if its needed timecodes are missing.

For example, if you submit five distinct TikTok videos with synthetic outcomes:

| Input | Result | Acceptance | AI minute estimate if charged per started minute |
| --- | --- | --- | ---: |
| A, 45s | Native caption | Usable | 0 |
| B, 45s | AI speech result | Usable | 1 |
| C, 61s | AI speech result | Usable | 2 |
| D, 30s | Missing required timecodes | Not usable | Check actual events |
| E, 80s | No text / error | Not usable | Check actual events |

Three of five meet the acceptance criteria. The two accepted AI results estimate three started minutes, not two (round each separately). This does not determine the invoice: a delivery that fails *your* acceptance rule can still incur a result event, and the run may have overhead or charges for other work. Read posted event counts and actual payment separately.

## 3. Illustration of the price sensitivity

As observed on December 27, 2026, [TikTok](https://apify.com/tubetext/tiktok-transcript/pricing#all-events) lists a Free-plan primary transcript rate of $1.50/1,000 and Actor Start $0.0011; [Reels](https://apify.com/tubetext/instagram-reels-transcript/pricing#all-events) lists $10/1,000 and Start $0.00005. The [mixed-platform peer](https://apify.com/joshcompanion/instagram-tiktok-transcript-scraper/pricing#all-events) lists $8/1,000 and Start $0.00005.

Assume 100 distinct accepted short clips, native captions for every TikTok, no additional-minute or OCR events, and one Start unit per nonempty job. These are **hypothetical list-price costs before credits**, not live runs or coverage measurements.

| Input composition | Separate jobs | Mixed job |
| --- | ---: | ---: |
| 50 Reels + 50 TikToks | $0.57615 | $0.80005 |
| 76 Reels + 24 TikToks | $0.79715 | $0.80005 |
| 77 Reels + 23 TikToks | $0.80565 | $0.80005 |
| 80 Reels + 20 TikToks | $0.83115 | $0.80005 |

In this narrow model the ordering changes between 76 and 77 Reels. Real quote comparisons must match inputs, speech vs captions, duration, required outputs, actual event charges and retry/normalization effort; AI minutes, OCR, missed results and extra work can change the ordering. Do not assume a credentialed or private source is accessible, or use the workflow to obtain restricted media.

For each alternative report: unique inputs, usable transcripts, actual accepted billable events, actual pre-credit cost, credits or discounts separately, and manual review time. Calculate cost per usable transcript only when there is at least one usable result. Do not use a successful run or the number of submitted links as proof of full delivery. No real Actor was run for the examples above.
