# A Reddit video download has no audio: check the rendition before transcribing

A playable video file can contain only a picture stream even when its source post plays with sound. In that case, an empty speech transcript is not evidence that the original post was silent.

An [October 2026 Redlib issue](https://github.com/redlib-org/redlib/issues/590) describes this exact discrepancy: the browser plays the native Reddit video with audio, but the downloaded fallback MP4 has no audio stream. The reporter distinguishes the valid video-only file from a corrupt file. This is a report about Redlib, not a verified defect in TubeText.

## Inspect the file you already have

For a media file that you are authorized to process, use a local media inspector (for example, FFprobe):

```sh
ffprobe -v error -select_streams a \
  -show_entries stream=index,codec_name,duration \
  -of json your-authorized-file.mp4
```

An empty audio-stream list after a successful inspection means that particular file has no audio stream. An inspection failure is unknown, not an empty stream list. A detected audio stream is not proof of intelligible speech; it could be music, silence or an incomplete recording.

## Distinguish the source post from the file

| Illustrative observation | Interpretation | Next action |
|---|---|---|
| Source audibly contains speech, file has no audio stream | Rendition mismatch | Check the authorized source post and its available audio |
| File has audio, decoded audio contains music only | No speech in inspected audio | Record the checked scope |
| File inspection fails | Unknown | Inspect the error |
| Only a video-only file is available; source not checked | Original speech unknown | Do not infer silence |
| Same source audio is decoded and speech transcribed | Speech available | Preserve source ID and timestamps |

Track the source post URL, the rendition or file inspected, check time, stream inspection result and transcript outcome separately. These are illustrative downstream fields, not an Actor output schema. A declared audio representation is not evidence that its bytes were obtained or decoded.

[TubeText Reddit Video Transcript](https://apify.com/tubetext/reddit-video-transcript) accepts public Reddit-hosted video posts and v.redd.it links and documents Whisper transcript text, timestamps and optional SRT. Its documented scope excludes externally hosted video links in text posts. Preserve the original post link when available, rather than substituting a known video-only file. Do not attempt to access private or restricted media. Check the current product pricing for applicable charges before running.

This static checklist does not claim a live test, automatic recovery of missing audio, or guaranteed transcript coverage.
