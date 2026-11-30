# Budget Steam review exports separately from AI reports

A 500-review CSV and a report per game answer different questions. Export the rows when you need to inspect individual complaints or keep evidence. Use the report to find themes, not to count how often a complaint occurs across all reviews.

## Pick what you actually need

- **Review export:** Set the review count, language and date window. Keep `aiInsights` off if you only need rows. The game summary is separate; turn `includeGameDetails` off if you don't need it.
- **Summary and report only:** The [input schema](https://apify.com/tubetext/steam-reviews-scraper/input-schema) documents `maxReviewsPerGame: 0` for no exported review rows, while allowing game summaries and AI reports. Enable `aiInsights` explicitly if you want a report. Zero exported rows doesn't mean the report reads zero reviews.
- **Both:** The Actor describes the report as reading up to 300 reviews per game. Exporting 500 rows doesn't make it a 500-review analysis or tell you which rows fed the report. Don't use its estimated shares as exact counts over the export. Keep the raw sample if you need to verify a finding.

## Example: three games on Apify's Free plan

These are illustrative charges before credits, assuming one billed start and successful delivery of every listed item. The [current event table](https://apify.com/tubetext/steam-reviews-scraper/pricing) prices review rows, game summaries, AI reports and Actor Start separately.

| Deliverables | Calculation | Illustrative total |
|---|---|---:|
| 500 reviews per game, no summaries or AI | 1,500 × US$0.0002 + US$0.00005 | US$0.30005 |
| 3 summaries and 3 AI reports, no review rows | 3 × US$0.002 + 3 × US$0.05 + US$0.00005 | US$0.15605 |
| All three outputs | 1,500 × US$0.0002 + 3 × US$0.002 + 3 × US$0.05 + US$0.00005 | US$0.45605 |

Compare the actual delivered row types and charged events after a run. A summary-only dataset does not provide source review rows to audit the report later. This is a pricing and input-schema example; no Actor was run for it.
