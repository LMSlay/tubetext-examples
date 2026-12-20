# Check YouTube replay captions before handoff

If your livestream had automatic captions, don't email the replay as “transcript ready” as soon as the stream ends. YouTube says the live automatic track is not retained on the recording. The archive can get a separate automatic track later, and its wording may differ. A running chat replay says nothing about whether the speech track is available.

## A handoff check for the editor

1. **Confirm the archive.** Save the actual watch URL/video ID, runtime and check time. If an edited cut is going to the recipient, verify the captions on that cut rather than a longer original upload. A stable video link is not evidence that the underlying cut stayed unchanged.
2. **Check the language and range on the replay.** Use the player or, for a video you manage, check the published subtitles in Studio. Spot-check an early spoken section, a middle point and the last spoken segment. Record times checked rather than promising full coverage.
3. **Give the recipient a status they can act on.**

| What you observed | Handoff status |
| --- | --- |
| People can watch; chat scrolls; the requested caption track isn't visible. | Replay ready, captions not yet observed. Recheck before paying to generate another track. |
| Captions start correctly but the final segment has no captions. | Partial coverage. Provide the last verified time and check the missing section separately. |
| Captions match the intended cut and language at the points you checked. | Ready for sampled export. Flag any unreviewed section or unverified wording. |
| Chat disappears after an edit. | Check the caption track independently. YouTube documents that editing streams in its video editor removes chat replay. |

For an eligible replay with public captions, [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast/input-schema) documents `includeSrt` for a subtitle export. Pass `aiFallback: false` when this step should only look for captions. If the extraction result is missing or inaccessible, do not replace it with chat, mark the source as permanently captionless, or silently switch on separately billed transcription. This is a workflow example, not a live replay test or a promise of access.

[YouTube: automatic captions](https://support.google.com/youtube/answer/6373554?hl=en) · [YouTube: live chat](https://support.google.com/youtube/answer/15268877?hl=en)
