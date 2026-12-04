# A missing App Store Analytics row is not zero impressions

Use this check when a detailed export lacks a traffic segment even though the broader report shows activity. It applies to your own authorized App Store Connect reports, not to competitor analytics.

Apple’s [Discovery and Engagement report](https://developer.apple.com/documentation/analytics-reports/app-store-discovery-and-engagement) summarizes App Store events such as impressions and page views. Start with Standard if its dimensions answer the question. Detailed adds dimensions, but [Apple’s privacy safeguards](https://developer.apple.com/documentation/analytics-reports/privacy) can omit low-volume rows and add statistical noise. The extra detail is not a complete breakdown of the Standard report.

| Fictional result for the same app and report period | Safe conclusion |
| --- | --- |
| Standard records 24 impression events in a territory | The broader row records 24 events, not necessarily 24 people. |
| A narrower page-level row is missing in Detailed | Mark that slice unavailable, not 0. Don't infer how many devices it had. |
| A public review from that territory mentions confusing screenshots | Log the concern as qualitative feedback. It doesn't reveal whether the person was in the missing slice or how often people had the problem. |

Before comparing, check the report date’s [completeness](https://developer.apple.com/help/app-store-connect-analytics/overview/analytics-reports-api/), and match app, territory, event type, reporting period and the unit (events or unique devices). Do not use subtraction across report types to reconstruct a withheld value or sum unique-device counts across overlapping segments. If the broad view is adequate, work at that grain; otherwise leave the narrow result unknown.

Use a [public written-review sample](app-store-rating-vs-written-review-sample.md) to organize feedback themes, not as an impression, download or conversion denominator. This is a synthetic example. No account data or Actor run was used, and a public review export cannot read private App Store Connect analytics.
