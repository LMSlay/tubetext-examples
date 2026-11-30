# Monitor new app reviews without missing changes to old ones

Use [TubeText App Reviews](https://apify.com/tubetext/google-play-reviews-ai/input-schema) to keep a queue of newly seen reviews. Keep a separate snapshot if you also need to know whether an existing review changed or received a reply.

## Pick the export for the question

- **What new feedback arrived?** Keep the app, storefront, language and filters consistent. For Google Play, use `sort: "newest"` and `onlyNew: true`. The Actor documents that it remembers delivered review IDs and that newest-first monitoring can stop at the first previously delivered review.
- **Did support reply or did the reviewer change their text?** For Google Play, re-read a bounded recent window with `onlyNew: false`. Compare with the prior snapshot by app and review ID when the ID is present. Keep the old and new observations separately. If a previously tracked review is missing from the new sample, mark it unseen in this sample, not deleted or unanswered.
- **Did a different storefront or language produce different feedback?** Treat it as a new comparison. Preserve the input and source storefront alongside the rows. The Apple App Store link's country takes precedence over the country input; the language input is for Google Play.

### Fictional example

On Monday the export has review A, with no visible developer reply. On Tuesday a new review B arrives and support replies to A. The new-review export may deliver B only; to measure reply changes, make sure the Tuesday snapshot actually contains A and compare its visible reply fields with Monday's.

A `no_new_reviews` result is not proof that no older review changed. The [Pricing tab](https://apify.com/tubetext/google-play-reviews-ai/pricing) lists review rows, app summaries, AI reports and applicable start events separately. Review the enabled options before scheduling, even when you expect no new reviews.

This example illustrates the comparison; it is not a live Actor run or a coverage guarantee.
