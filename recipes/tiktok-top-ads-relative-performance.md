# Read TikTok Top Ads’ 0–100 graph without comparing raw clicks

I maintain TubeText. This guide uses made-up numbers, not a live campaign or Actor run.

Found a spike in the second-by-second graph? Use it to decide **which part of that ad to review**, not which ad earned the most clicks. TikTok's [Top Ads one-pager](https://ads.tiktok.com/business/library/NA_Creative_Center_Top_Ads_One_Pager.pdf#page=1) says the graph indexes the selected metric from 0 to 100, where 100 is the peak in the video. The [dashboard instructions](https://ads.tiktok.com/resources/help/article/how-to-use-the-top-ads-dashboard?lang=en-0) distinguish this relative graph from the list's sort metrics. A 100 in the graph is not 100 clicks, 100% CTR, or the same number of clicks as another ad's 100.

| Synthetic ad | Click metric peaks at | What is visible nearby | What to do |
| --- | --- | --- | --- |
| A | 00:03, index 100 | Product appears and the opening title changes | Review 00:02–00:04 for candidate hooks |
| B | 00:09, index 100 | Price and call to action appear together | Review 00:08–00:10 for candidate CTA timing |

Neither row proves which ad drove more clicks, nor which visual caused that peak. If comparing separate creatives, keep the objective and observed metrics explicit; see [the shortlist recipe](tiktok-top-ads-compare-one-objective.md). For your own ads, keep absolute or rate metrics from your account separately and test one variable with the same success metric before attributing an effect.

For a repeatable review, note the metric you selected and the timestamp. Record the on-screen event in a separate column, then tag it as a hypothesis. [Video Breakdown AI](https://apify.com/tubetext/video-breakdown-ai/input-schema) can help annotate a supported video that you are authorized to process. It does not supply the dashboard’s relative graph or prove why a peak happened. TikTok says [showcase creatives are watermarked and not downloadable](https://ads.tiktok.com/resources/help/article/asset-authorization-top-ads?lang=en); inspect those in the dashboard and use your own authorized source file or supported URL for analysis. Check the [Actor’s pricing](https://apify.com/tubetext/video-breakdown-ai/pricing) before running it.
