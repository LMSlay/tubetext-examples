# Facebook Reel link resolved, but the transcript is still missing

A resolved Reel ID is useful for tracking a video. It does not establish that the media was retrieved or that speech was decoded.

A public [October 2026 yt-dlp issue](https://github.com/yt-dlp/yt-dlp/issues/17906) illustrates this distinction: a share link reached a specific Reel ID, but the extraction stage failed before downstream processing. This is a historical report from another tool, not a TubeText incident or evidence that Facebook currently behaves the same way.

## Keep the checkpoints separate

For a batch of public Facebook videos that you are authorized to process, retain the original submitted URL, the resolved video ID if available, the check time, and the outcome of media retrieval. Do not overwrite the original URL with the ID; you may need to reproduce the original input.

| Illustrative case | Resolved ID | Media decoded | Speech result | What to do |
|---|---|---|---|---|
| A | Known | Yes | Text available | Keep text and timestamps |
| B | Known | No | Unknown | Inspect the retrieval error; do not mark as silent |
| C | Known | Yes | No speech confirmed | Record no speech |
| D | Unknown | Unknown | Unknown | Check the input link and access scope |
| E | Known | Unknown | Blank text, no diagnostic | Keep outcome unknown |

These are fictional downstream tracking states, not fields guaranteed by an Actor. An empty string alone cannot distinguish cases B, C and E. Retain the source error if provided. If the output does not give sufficient evidence, leave the state unknown rather than manufacturing a reason.

## Choose the right extraction step

[TubeText Facebook Video Transcript](https://apify.com/tubetext/facebook-video-transcript) documents public video/Reel links, Whisper speech recognition, timestamps and optional SRT. Its documented input examples are direct watch and Reel URLs. Use a direct public link when you have one; do not assume that an arbitrary share URL is supported or that a resolved ID authorizes access to private content.

If an existing published caption track is sufficient, retrieving that track instead of generating another transcript may fit your workflow. A caption-only tool may have no captions even when the video contains speech; a media-access failure is different again. Neither should be treated as confirmed silence.

For periodic exports, compare each input's outcome before interpreting missing speech as a change in what a creator said. Only retry a genuinely retryable public retrieval failure within your budget and access rules. Check the current Actor pricing for all applicable fees before running.

This is a static integration checklist, not a live run, a statement about current failure rates, or a guarantee of media access.
