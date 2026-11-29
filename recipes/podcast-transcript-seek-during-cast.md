# Podcast transcript jumps locally but not during casting

If a transcript timestamp works on the phone but the TV keeps playing from the old spot, first check which player received the seek. A new transcript will not fix a command sent to the inactive local player.

## Isolate the failure with one episode

1. Use the same known audio file locally and on the Cast receiver. Use an original test recording or audio you have permission to use. Pick a line with an easy-to-recognize spoken marker and check that the cue lines up locally.
2. While casting, confirm the receiver has the right episode loaded and supports seeking. Google's [Web Sender RemotePlayer](https://developers.google.com/cast/docs/reference/web_sender/cast.framework.RemotePlayer) exposes `isMediaLoaded`, `canSeek` and the remote position. The [RemotePlayerController](https://developers.google.com/cast/docs/reference/web_sender/cast.framework.RemotePlayerController) seeks to the remote player's `currentTime`, in seconds.
3. Tap the cue. Check both the receiver's reported position after the seek and the line you actually hear. A moved sender slider is not evidence that the receiver moved. In a protocol trace, compare the media session and the originating request with the [Cast media status](https://developers.google.com/cast/docs/media/messages). A receiver can adjust an out-of-range target.
4. Disconnect, then verify that local playback resumes at the last remote position only if the local player is loading the same audio revision. The Web Sender exposes a nullable `savedPlayerState` for this handoff. No saved state is not a recorded position of zero.

## Read the symptoms

| Fictional observation | Check first |
| --- | --- |
| Sender jumps to 02:30.500; receiver audio continues around 00:30. | Active player routing, media session and seek availability. |
| Target reads 150500, but the controller expects seconds. | The parser needs to convert 150500 ms to 150.5 s, not round it to a minute or pass raw milliseconds. |
| Receiver lands near 02:30.500 but plays a different sentence. | Compare the media revision and actual spoken marker; dynamic ads or edited audio can change alignment. |
| Captions around 02:30 load but the chapter menu is empty. | [Chapters and caption cues are separate](podcast-chapters-vs-transcript-cues.md). Test the chapter source and the seek independently. |

For authorized RSS and Apple Podcasts episodes, [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/output-schema) is an optional source for timed text. It does not implement Cast seeking, asset verification or chapter publishing. If an existing transcript already aligns locally, debug the player before running another transcription. The examples above are synthetic; no actor or Cast device was used here.
