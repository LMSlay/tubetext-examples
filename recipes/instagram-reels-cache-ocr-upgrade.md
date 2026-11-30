# Add on-screen text to a Reel you already transcribed

You already have spoken transcripts for a batch of public Reels. The editor asks for the offer printed on the last frame of five of them. Request on-screen text (OCR) for those five links, not the entire profile or original dataset.

## Check what the previous result contains

- If it already includes the on-screen text you need, reuse the saved row. Spot-check the last frame: an omitted date, decimal point or currency can change the meaning of an offer.
- If the previous run only transcribed speech, switching on `includeOnScreenText` changes the output options. [TubeText's cache](https://apify.com/tubetext/instagram-reels-transcript#reuse-successful-results-across-inputs-optional) requires matching options and maximum reel length. A speech-only cache entry does not make the new OCR run a cache hit.
- For an identical request, recent complete results can be reused for 24 hours within the same account and actor if caching is enabled and available. Confirm `cached: true` on the returned row. Its `cachedAt` is the snapshot time, not evidence that the video was inspected again. Avoid `forceRefresh` unless fresh processing is intended; see the [input schema](https://apify.com/tubetext/instagram-reels-transcript/input-schema).

## Budget just the shortlist

For the separate extraction, use the exact public links that you are authorized to process and set `includeOnScreenText: true`. Keep the spoken and on-screen versions separately and record the source link and extraction time. When no text comes back, verify the relevant frame rather than treating an empty field as proof there was no text.

**Fictional example:** five billable speech results, three billed on-screen-text events, zero extra-minute events, and one applicable start total **$0.05605** before credits at the [published Free-plan rates](https://apify.com/tubetext/instagram-reels-transcript/pricing). This is the cost of the second pass in that example; it excludes the original batch. On-screen text can also produce a billable event on a music-only Reel if text is found. Your run's usage records determine what was charged. No live run was performed for this guide.
