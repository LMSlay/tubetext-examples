# Check a YouTube transcript Actor replacement before changing a workflow

A transcript step can stop working when a referenced Actor is removed or deprecated. There are two separate checks: whether the reference points to a usable listing, and whether its documented input and data match the next step. A passing listing check does not run the Actor.

## 1. Check the exact Actor ID without starting a run

Use [Apify's Actor metadata endpoint](https://docs.apify.com/api/v2/actor-get), `GET /v2/acts/{actorId}`. For public Actors, use the namespace and Actor slug separated by `~`. For a public documentation link check, require the expected `data.username` and `data.name` and inspect `data.isDeprecated`. Flag an explicit `true` for review; don't turn a missing flag, rate limit, or network failure into a passing check. A 404 applies to that lookup, not to the input videos.

For [Apify's published YouTube audit example](https://github.com/apify/agent-skills/blob/main/skills/apify-ultimate-scraper/references/workflows/influencer-vetting.md), the input at the third step is a small sample of public video URLs from the preceding stage. Its consumer needs raw transcript text. The [reported stale reference](https://github.com/apify/agent-skills/issues/117) was checked by metadata only: the old slug returned `404 record-not-found`; `tubetext~youtube-transcript-fast` returned `200` with the expected namespace and `isDeprecated: false`. That is a point-in-time observation, not an endorsement by Apify.

## 2. Check the data contract before proposing a swap

[TubeText's input schema](https://apify.com/tubetext/youtube-transcript-fast/input-schema) names the URL list `urls`. `aiFallback` is on by default according to the schema; explicitly set it to `false` in a caption-only workflow so missing captions do not trigger transcription. Check pricing separately before any run. The [output schema](https://apify.com/tubetext/youtube-transcript-fast/output-schema) documents `videoId`, `status`, and `transcript`. Carry `videoId` from selection into the downstream join, and pass only usable `ok` rows with nonblank text to the classifier.

A fictional three-row fixture has A with text, B with `no_transcript`, and C with `error`. Only A enters scoring; the report includes text for **1 of 3** selected videos. Count B and C separately, and treat any requested ID missing from the export as uncovered, not as evidence that the video lacks captions. [An Actor lookup error has a different meaning](apify-actor-404-vs-missing-video-transcript.md).

No run, data submission, billing test or third-party workflow edit was made. TubeText Labs maintains the candidate Actor. Confirm compatibility with permitted input and an authorized small test before using it in production.
