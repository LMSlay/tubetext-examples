# Why TikTok ad watch time can exceed the length of the video

If Ads Manager reports 18 seconds of average play time for a 15-second ad, do not label it “120% of viewers completed.” TikTok includes replay time in average play time, while its count of plays reaching 100% excludes replays within the same impression. A new impression can count again, so the completion count is not unique people either.

**Synthetic example:** A 15-second ad plays in full twice during one impression. The example contributes 30 seconds of play time, one video start, and one play reaching 100%. A new impression from the same person can add another start and completion. Nothing here shows a website visit or a sale.

| What you want to know | What to log |
| --- | --- |
| How much time the ad accumulated per start | Ads Manager average play time per video view (replays included) |
| How many reported starts reached the end | 100% plays and starts from the same ad, scope and date range; label their ratio as completions per reported start |
| How the original creator post performed without spend | TikTok One organic values when that report is available; keep Spark Ads values on a separate row |
| Whether business results followed | Tagged destination arrivals and reconciled orders, independently of play metrics |

Compare clips with a similar length and keep the reporting scope fixed. Pick a timestamp worth inspecting, such as a call to action in the final two seconds; check the original source before guessing why the metrics differ. An edited clip or its transcript helps locate that cue, not identify who saw it.

Sources: [TikTok Ads Manager video play metrics](https://ads.tiktok.com/resources/help/article/video-play) · [TikTok One Project Reporting](https://ads.tiktok.com/resources/help/article/about-tiktok-one-campaign-reporting). This example uses no live metrics, Actor or ad spend.
