# Choose a YouTube transcript MCP or a visual video analyzer

A request to “watch this video” can mean very different jobs: read the speaker's argument, inspect what happens on screen, or count and compare editing decisions. A transcript is evidence of speech, not evidence that a button, product, or chart actually appeared.

## Route the question before spending

| Question | Evidence needed | First route |
| --- | --- | --- |
| What did the presenter claim? | Spoken text and timestamps | Native transcript or transcript MCP |
| What did the chart show? | View of the relevant chart | Visual analysis, then verify the specific frame |
| When did the offer first appear on screen and when was it spoken? | Both visual and speech timestamps | Visual analysis and transcript |
| Did the video cut exactly 14 times? | Complete cut evidence | Inspect the actual video; sampled analysis is not sufficient |
| What are people saying in a Reddit text thread? | Authorized thread text and comments | Read the thread, not a video transcription tool |
| What was said in a Reddit-hosted clip? | Speech in that clip | Reddit video transcription |

For a one-off video with accessible captions, manual copy and paste may be the simplest choice. Repeated, bounded batches with a stable output format are where an MCP or API can save repeated manual work. Don't turn every query into a billable analysis.

## Static routing example

These are **fictional observations**, not outputs or findings from a live Actor run.

- A 90-second tutorial states at 00:12 that the export button is green. The pictured UI at 00:12 has a blue button. The transcript establishes the statement, not the button's color.
- An advertisement displays its offer from 00:05–00:07 and says it at 00:21. If the visual sampling missed 00:05–00:07, the first observed visual offer remains unknown; 00:21 is only the first spoken offer.
- A silent product demonstration has no speech to transcribe. A missing transcript is not proof that there was no meaningful content.

Keep claim records separate: video ID, question, source modality, cited time range, supported / conflicting / missing, and whether a human checked the indicated frame. If you cannot verify the exact event, label it uncertain rather than invent a timestamp.

## Existing TubeText routes

1. [YouTube Transcript & Subtitles API](https://apify.com/tubetext/youtube-transcript-fast) documents video URLs, bounded channel and playlist inputs, preferred languages and timestamped transcript output. The [MCP setup](https://apify.com/tubetext/youtube-transcript-fast/api) uses the selected Actor via Apify. Check that the returned video matches your intended ID, language, status, and timestamp range. The default AI fallback for absent captions has a configurable duration limit. No-caption results and skipped videos must not be interpreted as video summaries.
2. [Video Breakdown AI](https://apify.com/tubetext/video-breakdown-ai) documents structured hooks, script, visual observations and pacing. Its README describes sampling up to 30 images. Longer captioned YouTube videos may use a mode with uniformly spaced samples and captions rather than continuous audio or cut detection; a slow download can fall back to frames alone. Verify claims about exact cuts, brief on-screen labels, audio and timing against appropriate source evidence.
3. [Reddit Video Transcript](https://apify.com/tubetext/reddit-video-transcript) is for public Reddit-hosted clips, not arbitrary text posts, subreddit discovery or comment threads.

Use only content you are permitted to process. Never paste tokens or private links into a public issue or an example.

## A bounded batch, not a promise about savings

Suppose you have 12 permitted videos and questions about spoken claims for all 12, but visual claims for only 3. Start with the transcript route where captions suffice, then request the visual analysis for those 3. If the picture is decisive and the frame isn't in the result, review that part of the original video. A failed or inconclusive result must remain a separate outcome in the batch.

| Record | Count (illustrative only) |
| --- | ---: |
| Speech questions | 12 |
| Visual checks requested | 3 |
| Visual claim confirmed | 2 |
| Visual claim unresolved | 1 |

Do not report three verified visual observations. The unit of evaluation is an answered question with appropriate evidence, not a successful run or connected MCP.

For a cost estimate, account for transcript events, AI per-started-minute events when enabled, Actor Start events, visual analysis events, longer-video fees, optional traffic, and any separately metered execution. Check current [transcript pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing) and [visual pricing](https://apify.com/tubetext/video-breakdown-ai/pricing); available plan rates and caps differ. Compare that total with manual review time and the number of accepted answers, using identical inputs and output requirements. No paid test, cost claim, client configuration, or video processing is represented by this guide.

*TubeText Labs — static workflow note, December 2026.*
