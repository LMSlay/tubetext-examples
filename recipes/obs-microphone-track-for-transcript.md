# Check which OBS audio track your transcript came from

If a screen recording plays correctly but the transcript contains the wrong speaker or misses the microphone, check the audio stream before changing the speech model.

OBS can put desktop and microphone audio together on one enabled recording track and retain each source on separate tracks. A normal player may play only one track at a time. Playback of the mix confirms neither that an isolated mic track was recorded nor that a transcription tool selected it.

## Make a quick two-source test

1. In OBS Advanced Audio Properties, assign the mix and each isolated source to distinct tracks. Enable the tracks you want in the recording settings as well.
2. Record a short sample. Say “mic check” into the microphone, then play a separate spoken phrase on the desktop. A good mic-only track has the first phrase but not the second. Remote participants routed through desktop audio will be omitted from mic-only audio.
3. Check the actual file you intend to transcribe. In the local player, switch tracks and listen; stream titles may be absent, so don't rely on names alone.

You can list audio streams in a local file with:

```sh
ffprobe -v error -select_streams a -show_entries stream=index,codec_name:stream_tags=title -of json recording.mkv
```

The output lists global stream indexes. It doesn't identify what was said. Use the two phrases to confirm the mapping. If you remux for an editor, recheck the delivered file; the extension alone doesn't describe the track map.

Keep the original timestamped transcript and note whether it refers to the mic, mix, or another source. When sharing a public video to a link-based transcript tool, verify what the published playback actually contains. Separate local OBS tracks don't automatically become choices on a published link.

This is a static troubleshooting recipe. It does not demonstrate local OBS-file uploads to a TubeText Actor.

Sources: [OBS multiple audio track recording guide](https://obsproject.com/kb/multiple-audio-track-recording-guide) · [OBS recording and remuxing](https://obsproject.com/kb/standard-recording-output-guide/) · [FFprobe documentation](https://ffmpeg.org/ffprobe.html)
