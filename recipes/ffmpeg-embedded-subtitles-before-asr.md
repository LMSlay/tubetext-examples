# Check MP4 subtitle tracks before paying to transcribe again

If an exported SRT is empty, first check whether the source already contains a usable text subtitle track. Work on a local file you have permission to process. [FFprobe](https://ffmpeg.org/ffprobe.html) can list just subtitle streams and their metadata; this does not modify the input.

```sh
ffprobe -v error -select_streams s -show_streams -of json input.mp4
```

Suppose the output shows stream index 2, codec `mov_text`, language `eng`, and stream index 3, codec `mov_text`, language `zho`. To convert the second track in that example, use the **absolute** stream index reported by FFprobe. Do not copy the subtitle stream bit-for-bit into an SRT file.

```sh
ffmpeg -n -v error -i input.mp4 -map 0:3 -c:s srt chinese.srt
```

[FFmpeg's manual](https://ffmpeg.org/ffmpeg.html) documents explicit stream selection and the distinction between copying a stream and encoding a different format. After the command, check exit status, ensure the file contains cues, and spot-check the selected language and two timestamps in playback. If a player used a separate sidecar file or a platform caption track, it may not appear in the container. An image-based subtitle stream needs an image-subtitle workflow, such as OCR with review, rather than conversion through a text subtitle encoder. If tags are missing, check the stream content instead of presuming a language.

If no usable subtitle exists and you have permission to process the audio at an accessible supported URL, [TubeText's documented media inputs](https://apify.com/tubetext/any-video-podcast-transcript/input-schema) can generate a new transcript and optional timed output. That is speech recognition, not extraction of an embedded track. Keep private recordings local and check [usage pricing](https://apify.com/tubetext/any-video-podcast-transcript/pricing) before choosing a hosted run. TubeText Labs maintains the Actor. Stream indices are illustrative; no file, FFmpeg invocation, or Actor run was tested for this guide.
