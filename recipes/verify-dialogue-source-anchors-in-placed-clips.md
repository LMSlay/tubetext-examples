# Verify the dialogue source range in a placed clip

A clip can sit in the right place on the edit timeline and still play the wrong line. Check the actual audio from its source in/out and selected track, not just the subtitle, anchor label, or timeline timestamp.

## A reproducible check

1. Record the asset ID and revision, original stream or track ID, source in/out, timeline position, and the expected words. Keep the clock and units explicit. [OpenTimelineIO distinguishes the clip's source range from its range in the parent timeline](https://opentimelineio.readthedocs.io/en/latest/tutorials/time-ranges.html). For retimed, nested, or mixed clips, use the editor's source mapping or verify the rendered segment separately; don't guess from timeline seconds.
2. Extract just the selected source range. For an authorized source with timestamps starting at zero, range 2–4 seconds, and the intended audio on the first audio stream:

   ```sh
   ffmpeg -i source.mov -map 0:a:0 -af 'atrim=start=2:end=4,asetpts=PTS-STARTPTS' -c:a pcm_s16le clip-a.wav
   ```

   Here `end` is the first sample dropped. Resetting timestamps after the trim does not move the source range. Verify track choice and timestamp origin before reusing the command. See the [FFmpeg atrim reference](https://ffmpeg.org/ffmpeg-filters.html#atrim).
3. Listen, or transcribe only the extracted slice and verify against the audio when the words are short, similar, or consequential. Record expected text, heard text, source range, and the result. Mark missing/unreadable media or unavailable tools as **not run**, never **passed**. Reject invalid or out-of-bounds source ranges before comparing.
4. Calibrate any automated comparison with both known-correct and deliberately wrong anchors. The [CreatorBrio engineering measurement](https://github.com/mk-global/creatorbrio/issues/462#issuecomment-7828991752) reports 28 of 30 correctly snapped lines of four or more words passing its selected threshold, but only 8 of 22 one- or two-word lines; no shifted clip passed in that sample. Those are project-reported results for its own clips, not a reusable threshold or independent validation. Include confusing near-matches, names, and short lines in your own review set.

## Small synthetic test

One source asset contains “bring the lantern here” at 2–4 s and “lock the western gate” at 8–10 s. The first six rows below leave the cut at the same 12 s timeline position. These are synthetic transcript fixtures, not recognition results.

| Source range / condition | Expected dialogue | Expected check |
| --- | --- | --- |
| 2–4 s, correct stream | bring the lantern here | Pass |
| 8–10 s, same edit position | bring the lantern here | Fail: wrong source range |
| 2–4 s, wrong expected text | lock the western gate | Fail: wrong anchor |
| 2–4 s, media/tool unavailable | bring the lantern here | Not run |
| 12–14 s, source ends at 12 s | bring the lantern here | Reject invalid range |
| 2–4 s, alternate track with different dialogue | bring the lantern here | Fail: wrong track |
| 2–4 s, correct stream, edit moved to 32 s | bring the lantern here | Still passes the source check |

Use a transcript of an authorized extracted clip as an aid, not as proof of what a different edit, track, or final render plays. [TubeText Video Breakdown](https://apify.com/tubetext/video-breakdown-ai) is an optional input for reviewing an authorized source clip; it does not read your timeline or verify its source mapping. This example does not run FFmpeg, recognition, or the Actor.
