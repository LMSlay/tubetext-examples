# Check whether visible captions are baked into the video

A video can show words even with the player's captions turned off. Text blended into the picture cannot be switched off or extracted as a normal subtitle stream. A separately delivered WebVTT or SRT file is a different artifact, even if it contains the same words.

[W3C's open-caption technique](https://www.w3.org/WAI/WCAG22/Techniques/general/G93) describes captions embedded as pixels in the video track. [Closed captions](https://www.w3.org/WAI/WCAG22/Techniques/general/G87) can be toggled in a supporting player. A visible product label or decorative title is not necessarily a caption for all speech and important sounds.

## Check an authorized local copy

1. Disable the player captions and inspect the same frame. If the words remain visible, check that you are seeing the downloaded video itself rather than an overlay still supplied by the platform. Compare against the original or check a decoded frame from the file.
2. List the container's subtitle tracks with [FFprobe](https://ffmpeg.org/ffprobe.html):

   ```sh
   ffprobe -v error -select_streams s \
     -show_entries stream=index,codec_name -of csv=p=0 input.mp4
   ```

   An empty successful result means FFprobe found no subtitle stream in that file. It does not rule out an external sidecar, a separate streaming rendition, embedded caption signaling inside a video stream, or text baked into frames. A track in the output likewise does not rule out duplicated baked-in text.
3. Ask whether you need selectable captions, the visible words, or a complete transcript. Recover an existing authorized timed file first. OCR can help recover visible words but cannot recover speech that wasn't displayed. Listen and verify timecodes, speakers, and relevant sounds before publishing captions.

## A small local test with synthetic footage

| Export | Words with captions disabled in local playback | Standalone subtitle streams |
| --- | --- | --- |
| A | “Save the original” still visible | None |
| B | No words | One |

For this test, a two-second blank source was exported once with FFmpeg's `subtitles` filter (A) and once with the unchanged video stream plus one `mov_text` track (B). At 1 second, A's decoded video frame visibly contained the text despite zero subtitle streams. B reported one track, and its decoded video frame matched the blank source byte-for-byte. B can offer a selectable track if the player supports it. Adding B's subtitle file to A can display two copies of the same line when captions are enabled.

[TubeText TikTok Transcript](https://apify.com/tubetext/tiktok-transcript/input-schema) documents transcribed speech, timestamps and SRT as separate outputs. An SRT export does not remove text already drawn into the video or certify that on-screen words and caption text match. Verify the output against the intended audio, especially if the clip has music, overlays, or different narration. No TikTok video, Actor run, or third-party footage was used in the test.
