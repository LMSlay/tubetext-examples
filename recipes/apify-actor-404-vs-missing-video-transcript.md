# An Apify Actor 404 is not a missing YouTube transcript

Keep your discovered videos when a transcript provider breaks. A 404 describes the particular HTTP resource you requested; it is not a caption result for every video in the input.

| Where the error occurs | What to preserve | What to check |
| --- | --- | --- |
| Actor lookup or start request | All requested video IDs; mark transcript collection as blocked | Have the request use the intended Actor ID and account; read the error type before changing provider |
| Reading results for a known run | Video IDs and the original run ID; mark the result as unread | Check the original run and its dataset reference, not the latest run of the Actor |
| Successful dataset read with no row for one video | Keep that video in your inventory as uncovered | Check pagination, output diagnostics, and whether the replacement provider maps to the same video ID |
| One matched row explicitly says captions were unavailable | Keep the video and that video's diagnostic | Decide whether to leave it blank or transcribe authorized media separately |

Use the [read-only Actor lookup](https://docs.apify.com/api/v2/actor-get) to check the provider reference. If you already have a run ID, the [run-specific dataset route](https://docs.apify.com/api/v2/actor-run-dataset-items-get) lets you inspect delivery without making a new start request.

## Sanity check before switching providers

Imagine a discovery stage produced three video IDs: A, B and C. If the provider fails before returning a run ID, keep all three and mark transcript coverage as unresolved. In a second fictional case, a saved replacement export has real text for A, an explicit no-caption diagnostic for B, and no row for C. Keep A as ready, B as reported unavailable, and C as uncovered. Don't join by array index: omitted or reordered items would put text on the wrong video. A report based on A alone should show that only **1 of 3** videos supplied text.

Check each provider's input and output separately. For example, [TubeText YouTube Transcript Scraper](https://apify.com/tubetext/youtube-transcript-fast/api) describes its own API and may use different fields from your prior integration. Review a saved export first; if you later choose to run a new Actor, check its current pricing and keep the test scope small. The cases above are synthetic; no Actor was run and a replacement is not guaranteed to restore every transcript.
