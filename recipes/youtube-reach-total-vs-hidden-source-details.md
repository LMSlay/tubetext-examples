# Reconcile YouTube Reach totals without inventing missing search terms

If your Reach report shows more views than the visible search-term rows add up to, don't relabel the difference as “direct traffic.” Keep the source total and the reported detail in separate columns.

[YouTube's Reach guide](https://support.google.com/youtube/answer/9314355) separates YouTube Search, External sites/apps and Direct or unknown. [Its limited-data guide](https://support.google.com/youtube/answer/9101241) says that low-volume search terms or external URLs may not be shown, while their views can still count in totals. The thresholds aren't published and can change. Not every missing row is necessarily a privacy threshold; row scope and display limits matter too.

## Compare one owned video, one date range, and one metric

| Source | Top-level views | Sum of visible detail views | Difference to leave unassigned |
| --- | ---: | ---: | ---: |
| YouTube Search | 125 | 75 (50 + 25) | 50 search views without shown terms |
| External | 36 | 25 (18 + 7) | 11 external views without shown site/app |
| Direct or unknown | 9 | Not broken out here | Not applicable |
| Other source types in this example | 40 | Not broken out here | Not applicable |

This fictional report has 210 views. The Direct or unknown source is still **9**, not **70**. The missing 61 detail views are already inside the Search and External subtotals, not additional traffic. If a subtotal or its breakdown uses different filters, dates, content or metrics, leave the difference uncomputed. Do not subtract percentages from view counts.

1. Use the native report for a video you own or manage. Save the period, video ID, filters, metric and extraction date. Treat suppressed terms as unavailable, not specific low-volume phrases.
2. Use visible search terms to pick topics worth checking. An external site sending people to a YouTube video is not the same direction as clicks from the video to your product page.
3. To evaluate acquisition, separately verify outbound clicks and paid orders with your own authorized data. Don't turn views, hidden terms, or clicks into sales.

[TubeText YouTube Channel Analytics](https://apify.com/tubetext/youtube-channel-analytics) documents public channel/video benchmarks and estimates. It is not access to a channel owner's private Reach breakdown or proof of paid results. All counts above are synthetic and were checked offline; no account report or Actor was run.
