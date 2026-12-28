# Check the App Store custom product page revision before interpreting reviews

A custom product page may highlight a feature that customers praise in app reviews. That makes a useful hypothesis for store-page research, not evidence that those reviewers saw that page or that the page increased downloads.

[Apple's configuration guide](https://developer.apple.com/help/app-store-connect/create-custom-product-pages/configure-multiple-product-page-versions) documents different preview assets and promotional copy for custom pages. A new approved revision can retain the page's existing link. If a page is disabled or deleted, visitors to the old link are redirected to the default page.

## Keep three kinds of evidence apart

| Evidence | Save | Do not infer |
| --- | --- | --- |
| Store page observation | App ID, original link, resolved page, storefront, localization, observation time, visible asset revision | That a past visitor saw the current version |
| App review | App ID, available review date and version, storefront scope, actual review text, privacy-safe review identifier when available | The reviewer came from this custom page or saw its highlighted feature before installing |
| Owner-authorized App Analytics | Page reference, effective revision dates if known, comparable territory, source and device filters, download and impression metrics | A randomized experiment, profit or causal feature impact from a before/after comparison |

A review mentioning offline use, for example, can suggest an honest screenshot concept showing offline mode. Check that the real app supports it. Do not attribute reviews to a particular page based only on their text.

## Fictional example: one URL, two revisions

The following is synthetic owner-report data, not a real Apple report. Assume all populated rows refer to the same territory, source type, device scope and comparable full reporting windows, with no pre-orders.

| Page | Revision/window | Unique impressions | First-time downloads | Redownloads | Conversion |
| --- | --- | ---: | ---: | ---: | ---: |
| P1 | A / before | 1,000 | 100 | 20 | 12% |
| P1 | B / after | 1,000 | 130 | 20 | 15% |
| P2 | A / after | Unknown | Unknown | Unknown | Unknown |
| P3 | Disabled / after | Unknown | Unknown | Unknown | Unknown |

Apple's [metric reference](https://developer.apple.com/help/app-store-connect-analytics/reference/metrics-definitions/) uses total downloads including redownloads (and applicable pre-orders) against unique device impressions. This produces 120/1,000 and 150/1,000 here, a difference of three percentage points or 25% relative. First-time downloads alone would produce different measures (10% and 13%). A difference between two windows is not proof that the edited image caused the improvement, and the figures do not establish revenue.

[Apple's custom-page analytics help](https://developer.apple.com/help/app-store-connect-analytics/acquisition/custom-product-pages/) describes a reporting requirement of at least five initial downloads for an individual page. A missing row can reflect insufficient data or a privacy protection; it is not evidence that the page earned precisely zero downloads. The detailed export also has stricter privacy rules. Do not try to reverse-engineer suppressed numbers.

P3 illustrates a separate issue: an old link can still open a listing even if its custom page is no longer active. Keep the destination and page state separate from the performance fields. If there is no verified historical revision boundary, report the whole window as mixed or unresolved rather than assigning it to B.

For a real controlled comparison, use Apple's [product page optimization](https://developer.apple.com/app-store/product-page-optimization/) and its eligible randomized treatments rather than treating traffic sent to separate custom pages as if it were randomly assigned. Evaluate conversion and downstream retention or proceeds separately.

## Where TubeText fits

[TubeText App Reviews](https://apify.com/tubetext/google-play-reviews-ai/output-schema) documents public review text, rating, date and app version when available, with an optional thematic insights output. The [Actor documentation](https://apify.com/tubetext/google-play-reviews-ai) warns that the current Apple public feed no longer provides the earlier full review stream and web pages expose limited featured reviews. A public sample is not an exhaustive customer population. Neither the review output nor its AI summary proves a custom-page assignment, historical page assets, download attribution, experiment results or profitability.

Review existing exports first, retain missing fields, and use only authorized owner analytics if measuring actual outcomes. Check [current pricing](https://apify.com/tubetext/google-play-reviews-ai/pricing) before a fresh run. This is a static worksheet published by TubeText; no app, test, campaign, private analytics or Actor run was changed or accessed.
