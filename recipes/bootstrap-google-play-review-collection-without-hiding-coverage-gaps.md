# Bootstrap a Google Play review collection without hiding coverage gaps

If you ask for the latest 500 Google Play reviews and receive fewer, don't report that the app has only that many reviews. First determine whether the requested sample was collected, saved and fully exported.

## Use different rules for the first sample and daily updates

Start with one exact Google Play app ID and one explicit country/language configuration. In the [TubeText review Actor input schema](https://apify.com/tubetext/google-play-reviews-ai/input-schema), `sort: "newest"` selects the sort order and `maxReviewsPerApp: 500` requests an upper limit, not a guarantee. Use `onlyNew: false` for the baseline. The schema says newest-first `onlyNew` can stop at the first previously delivered review, which makes it useful for a monitor but not an independent history sample. A limit of zero deliberately produces no review rows.

Keep the locale and filters identical when comparing later runs. Preserve actual review ID, timestamp and app version when present; leave absent metadata unknown, not guessed. Count unique observed review IDs after excluding summaries and other non-review rows. If a record has no stable ID, separate it for review rather than treating matching text or a shared display name as identity.

## Separate fetching from exporting

1. Record the exact completed run and dataset. If you exported a single page, read all pages of **that same dataset** before judging the upstream sample. [Apify's dataset API](https://docs.apify.com/api/v2/dataset-items-get) documents output-page offsets and limits; they don't fetch more reviews from Google Play.
2. Compare the number of unique IDs with the requested cap and record the oldest observed review timestamp. At the cap, the sample is capped. Below the cap without a confirmed upstream exhaustion signal, label coverage **unverified**, not “all available.”
3. If an update run delivers zero, report “zero new rows returned for this scope.” Don't interpret a timeout, a filter change, or an unfinished export as a verified absence of new reviews.

| Synthetic result | Report |
| --- | --- |
| 500 unique IDs available after exporting all dataset pages | Requested sample reached; full history not established |
| 378 unique IDs, upstream stop reason unknown | 378 observed; coverage unverified |
| Run failed before writing the dataset | Failed collection; review count unknown |
| One dataset page read, more rows advertised | Incomplete export; read more from the same run |
| Reviews cap explicitly set to zero | No review rows requested |

The [review-triage project issue](https://github.com/dinithiviranga/app-review-triage-agent/issues/4) illustrates a request for a 500-review baseline. The examples above are local QA cases, not a live run, a promise of sample depth or an integration with that project.
