# Triage Bilibili captions before requesting speech transcription

A Bilibili recommendation or research pipeline may need text only for videos whose titles and descriptions leave the decision uncertain. A downloadable caption track and a newly generated transcript solve different jobs. If the budget is captions-only, do not automatically send an absent track to a speech-to-text service.

A [public OpenBiliClaw feature request](https://github.com/whiteguo233/OpenBiliClaw/issues/57) (June 2026) describes exactly this kind of selective enrichment and explicitly excludes costly audio transcription and OCR. A separate [OpenCLI track metadata issue](https://github.com/jackwener/opencli/issues/2545) describes the downstream cost of distinguishing uploader captions from AI tracks; the maintainer reported implementing the field in October, with offline validation rather than a live authenticated test.

## Keep the selection separate from the extraction result

This is a fictional example, not a Bilibili result or a tested integration. Scores below are illustrative input to your own ranking system, not calibrated probabilities.

| Video | Metadata score | Caption state | Next action in captions-only mode |
|---|---:|---|---|
| A | 0.86 | Not inspected | Accept based on metadata; do not request captions |
| B | 0.53 | Uploader track retrieved | Evaluate its text; preserve track origin and language |
| C | 0.51 | AI track retrieved | Evaluate with AI provenance; verify important names against the source |
| D | 0.57 | Request failed | Mark unknown; retain metadata-only decision or retry within policy |
| E | 0.56 | No downloadable track found; text burned into video | Keep metadata-only decision; no automatic OCR |
| F | 0.49 | No track offered by the checked interface | Keep metadata-only decision; no automatic ASR |
| G | 0.23 | Not inspected | Exclude based on metadata |

Only B–F are in the illustrative selection interval 0.4–0.7. Only B and C provided text, so the example has **2/5 selected videos with retrieved captions**, not 2/7 total coverage and not proof that the others contain no speech.

Keep an exact video/part reference, selected language, observed track source (uploader, platform-generated, translated, or unknown), retrieval state and observation time. A network failure is not evidence a video lacks captions. Text visible in the video itself is not necessarily a downloadable track. Never label a newly generated transcript as the uploader's captions.

## When another transcription workflow is appropriate

[TubeText Bilibili Video Transcript](https://apify.com/tubetext/bilibili-video-transcript) documents audio transcription using Whisper, with timed output, SRT and optional English summaries. Its public documentation does not promise a native-caption-only setting or uploader-track provenance. Treat that as a separate, intentionally selected speech-transcription step only when your workflow permits it and you have budget and rights to process the material. An English summary is not the full English caption track.

Before running, review the Actor's current [input](https://apify.com/tubetext/bilibili-video-transcript/input-schema) and pricing in the Store, use a small permitted sample, and keep metadata-only decisions independent of any optional paid processing. No Actor or browser extraction was run for this example.

Published by TubeText Labs. External issue links document independent workflow requirements, not endorsements or requests for promotional replies.
