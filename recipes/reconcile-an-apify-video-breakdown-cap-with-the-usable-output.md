# Reconcile an Apify video analysis cap with what was delivered

A run can finish without the video analysis you expected. Check the run status, the bill and the brief separately before increasing the spending limit or retrying the batch. A row labeled not charged is not an itemized receipt for the entire run.

## Start with one already completed run

1. Record the video, the expected deliverable (such as a hook summary or observations about visual cuts), the selected mode, the run's plan and spending cap. Note whether the input included one clip or expanded a channel or playlist.
2. Compare the dataset with that request. Exclude error and summary-only rows when counting usable item-level results. If the brief required actual cut observations and a result is labeled as a caption-only analysis, that result is not usable for that requirement even if the text summary is useful.
3. In the run's available billing view, read the named event counts: start, usable analysis, extra duration and any separately billed traffic. Keep unknown events unknown. [Apify's pay-per-event documentation](https://docs.apify.com/actors/monetize/pay-per-event) distinguishes an event's price and count from the run limit. Check which event did or did not fit; don't infer event order from a final total.
4. Report total observed spend and usable results separately. If there are zero results for the brief, cost per usable result is undefined, not zero. For a batch comparison keep that spend in the total even though the run delivered nothing usable.

## A fictional short-clip example

Suppose the event price list is $0.00005 to start, $0.03 per short-video result, and $0.015 per residential MB when that mode is selected. At a $0.05 cap, one short result and one billed MB would total $0.04505. One start and three billed MB would also total $0.04505 **without any result**. These are different hypothetical receipts for the same dollar amount. Neither shows how a particular Actor orders its events, or whether it charges traffic on a failed attempt.

[TubeText Video Breakdown](https://apify.com/tubetext/video-breakdown-ai) documents analysis modes and optional traffic costs; check the [event table](https://apify.com/tubetext/video-breakdown-ai/pricing) for current plan rates. The spending limit is a cap, not a quote or guarantee that a result will fit. This static guide uses no live run or customer receipt.
