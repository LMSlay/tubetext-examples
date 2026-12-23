# Triage TikTok caption-quality notices with separate evidence

If a creator dashboard suggests adding clear captions even though the published video appears to have them, avoid treating the dashboard notice, a transcript, and the displayed captions as interchangeable evidence. A notice is a platform observation, not a diagnosis of every frame or a calculation of earnings.

## Keep three observations for the same video

1. **Text evidence:** Record the exact TikTok video ID, URL, language, the time the transcript was collected, and the text source. The [TubeText TikTok Transcript output schema](https://apify.com/tubetext/tiktok-transcript/output-schema) documents `videoId`, `status`, `source`, `captionType`, `language` and `timestampedText`. A successful AI transcript shows that speech was transcribed; it does not establish that the original post contained a native caption track.
2. **Playback evidence:** On a video you own or are authorized to review, check the published version with captions on and off, where those controls exist. Record timestamped observations, distinguishing visible speech captions, unrelated overlay text, and no observed text. A [Video Breakdown report](https://apify.com/tubetext/video-breakdown-ai/output-schema) can help locate relevant shots and on-screen text; it is not an exhaustive frame-by-frame readability test. Check actual playback around transitions, on the intended device, and at the edges of the screen.
3. **Dashboard evidence:** The creator can record the advisory text and the time it appeared in their own authorized account. Keep the advisory, video identifier, eligible views and earnings information private. Never infer an advisory from the public transcript or assume that an advisory was cleared because captions were edited.

If the observations were made from different video IDs or revisions, mark them as incomparable rather than joining by title. If a source was not available, record unknown rather than absent.

## Example review matrix

These are fictional records for a static example, not observed TikTok posts or API results.

| Video | Transcript evidence | Playback check | Owner's advisory | Next review |
| --- | --- | --- | --- | --- |
| A | Native auto caption, same video | Caption visible at checked moments | Present | Retain both observations; verify readability separately |
| B | AI transcript | Only a decorative title noticed | Present | Check whether speech captions are actually presented |
| C | Native creator caption | Final portion unreadable behind UI | Present | Review final playback and adjust owned source if appropriate |
| D | AI transcript | Not checked | Unknown | Playback review needed; do not assert captions are absent |
| E | Native caption from a different upload | Visible on new upload | Present on old upload | Reject cross-upload match |
| F | No transcript retrieved | Native track not checked | Unknown | Unknown; retrieval failure is not evidence of absence |

An editor can record observations in a local table with video ID, upload revision, observation timestamp, source, caption type, sampled time range, playback observation, and optional private dashboard state. Preserve original data rather than replacing it with a single verdict.

TikTok's [Creator Rewards explanation](https://newsroom.tiktok.com/introducing-the-new-creator-rewards-program?lang=en) describes several independent considerations, including original content, time watched, search relevance and engagement. A caption advisory alone is not sufficient evidence that a particular RPM or payout was caused by captions. This workflow does not predict earnings, certify platform compliance, clear warnings, or guarantee an appeal outcome.

Use permitted media and authorized analytics only. Do not share account screenshots, revenue details or third-party media in public workbooks. No live Actor or platform diagnostic was executed for this example.
