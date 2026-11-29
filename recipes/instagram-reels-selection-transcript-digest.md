# Turn selected Instagram Reels into a transcript digest

Start with a list of public Reel links you are allowed to process. That list might come from a teammate's shortlist or your own research sheet. The [Instagram Reels Transcript input schema](https://apify.com/tubetext/instagram-reels-transcript/input-schema) accepts Reel links and public profile inputs; it does not enumerate your personal saves or likes. Do not enter session cookies or private links.

## Keep two separate tables

- **Selection log:** Record the source list, public Reel link, when someone selected it, and why it matters. The same Reel may have several selection reasons; keep those without duplicating the transcript job.
- **Transcript results:** Keep one row per distinct Reel shortcode, alongside the original URL, processing status and speech transcript. Retain post caption and optional on-screen text as separate fields. A missing transcript is not a spoken quote and does not need to be silently replaced by the [post caption](instagram-reel-caption-vs-transcript.md).

Fictional example: Your team adds Reel A to both “opening hook” and “product demo,” adds Reel B for a quote, and adds Reel C as metadata-only. Keep four selections in the log, but send only two unique links, A and B, for transcription. In the digest, A can appear under both tags with a single transcript and the same source link. If B returns no usable speech, flag it for review; do not invent a quote.

## Keep last week's transcript out of this week's bill if it is still usable

Reuse the successful export you already saved for the same Reel and options, if you do not need a fresh snapshot. Decide separately whether the new job requires timestamps, an SRT, or on-screen text. The Actor documents optional cache reuse only for eligible successful results under matching settings; it is off by default, not permanent and not a substitute for your own record of what was selected and delivered. Check [current pricing](https://apify.com/tubetext/instagram-reels-transcript/pricing), including starts and optional events, before running.

This walkthrough uses synthetic Reel labels. It reads no accounts or videos, runs no Actor and claims no savings or quote accuracy from a live test.
