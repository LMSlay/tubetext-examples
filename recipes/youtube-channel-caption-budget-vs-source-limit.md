# Set a source limit and a dollar budget for a YouTube channel caption batch

If you send two public channel links to [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast), setting `maxVideosPerSource` to 100 selects up to **100 from each channel**. It does not set a 100-video batch limit or a dollar limit. For channel links, `channelSort: "newest"` selects newest first. Set `aiFallback: false` explicitly if you only want existing captions; the fallback is on by default. See the [input schema](https://apify.com/tubetext/youtube-transcript-fast/input-schema).

## Estimate charges before starting

| Caption-only example, Apify Free rates | Assumed billable captions | One applicable start included |
| --- | ---: | ---: |
| One source delivers 100 | 100 | US$0.25005 |
| Two sources deliver 100 each in one run | 200 | US$0.50005 |

The [event table](https://apify.com/tubetext/youtube-transcript-fast/pricing) lists US$0.0025 per primary transcript and US$0.00005 for the applicable start. These are synthetic estimates before shared Apify credits, not invoices or guarantees of caption coverage. The two-source row assumes distinct deliveries. If AI fallback is on, separately priced audio minutes can change the cost.

## Control the total and check the existing run

- **Need one combined shortlist of 100?** Make a list of 100 distinct video IDs across sources and supply their video URLs directly. Keep the original source next to each ID so you can reconcile the results.
- **Need a per-run dollar ceiling?** The [Run Actor API](https://docs.apify.com/api/v2/actors-runs-post) documents `maxTotalChargeUsd` as a URL query parameter, separate from the Actor input. Check the effective run option and any minimum the Actor enforces. `maxItems` is documented for pay-per-result Actors and is not a substitute for the budget option on this pay-per-event Actor. A per-run ceiling is not a budget shared by all runs.
- **Working with an exact US$0.25 limit?** Under the first row's assumptions, 100 captions plus the applicable start cost slightly more than US$0.25. The arithmetic fits 99 captions plus that start, but does not predict how many the run will deliver. Check its charged event counts and dataset together; an incomplete dataset alone does not establish that a cap stopped it. Reuse the existing run results before starting another paid run.

This is a static planning example. No Actor run, actual charge, or live stopping behavior was tested.
