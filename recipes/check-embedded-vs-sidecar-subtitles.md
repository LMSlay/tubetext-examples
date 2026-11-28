# Check whether subtitles are embedded in an MP4 or saved next to it

A subtitle you can turn on in the player may be inside the video or loaded from another file. Check before running speech recognition again.

1. Look in the download folder for a separate SRT, VTT, or TTML file. It might use a language suffix. If you need to hand the video to someone else, include that companion file or verify the video contains a subtitle track.
2. Check the MP4 itself with [ffprobe](https://ffmpeg.org/ffprobe.html):

```sh
ffprobe -v error -select_streams s -show_entries stream=index,codec_name:stream_tags=language -of json video.mp4
```

A stream such as `mov_text` means the file contains an embedded timed text track. Check the language and a cue before assuming it's the one you want. An empty streams array means ffprobe found no subtitle stream in that file; it says nothing about external subtitles or text burned into the picture. Image-based subtitle tracks generally need OCR for a text export.

## A local test with one made-up cue

A two-second black MP4 sat next to an SRT file. Running the command on that MP4 found zero subtitle streams. After placing the same cue inside a second MP4, ffprobe showed an English `mov_text` stream. Extracting the first text stream back to SRT reproduced the original sample file byte-for-byte:

```sh
ffmpeg -n -i embedded.mp4 -map 0:s:0 extracted.srt
```

Use this conversion only for a text track you have permission to extract. Inspect more than the first stream if there are multiple languages. Timing, layout, and styling may not round-trip in more complex subtitles.

If you need a separate transcript for a supported public video, [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast) is a different workflow. It does not insert subtitle tracks into your local MP4. This example used synthetic local files only, not a download, live video, or Actor run.
