# Budget YouTube caption lookups separately from delivered transcripts

When two caption APIs both accept a list of videos, their headline prices can still measure different things. Keep counts for videos submitted, distinct IDs sent upstream, usable captions delivered in the requested language, and billable events. A missing caption doesn't necessarily mean the provider made no billable lookup, and a requested language isn't proof of what came back.

## Worked example: ten inputs, eight captions

Assume ten distinct authorized public videos, eight successful caption deliveries for each service, one applicable Actor Start for each, and no AI transcription. Use the published Apify Free rates as checked December 1, 2026, before shared credits:

| Service | Assumed billable events | Estimated total |
| --- | --- | ---: |
| [SteadyScrape](https://apify.com/steady-scrape/youtube-transcripts/pricing) | 10 lookups × $0.00250; 8 transcripts × $0.00500; one successful-run fee of $0.00300; one start of $0.00005 | $0.06805 |
| [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast/pricing), AI off | 8 transcripts × $0.00250; one start of $0.00005 | $0.02005 |

SteadyScrape [documents the lookup event](https://apify.com/steady-scrape/youtube-transcripts#pricing) for videos sent to its caption source, including no-caption results. Invalid or skipped inputs are different. For TubeText, [set `aiFallback: false` explicitly](https://apify.com/tubetext/youtube-transcript-fast/input-schema) for this comparison; the default is on. Price tables can change.

For an evaluation, compare the same authorized IDs and count requested-language, usable timed captions separately from any returned text. Preserve no-caption, unavailable, error and unknown-language outcomes separately where the provider exposes them. Use recorded charges divided by usable results when you have both, and report any missing result costs. This example isn't a live bill, a coverage comparison or an assurance that the same eight videos would succeed.
