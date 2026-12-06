# Check a voiceover against its scene window before exporting SRT

I maintain TubeText. These are synthetic timing examples, not voice generation, an Actor run, or a test of anyone else's pipeline.

A subtitle can fit the scene while the narration carries into the next shot. Shortening a subtitle doesn't shorten the audio. This check is for an **internal scene boundary**, even when everything fits inside the final video. For a subtitle past the end of the whole file, use [the media-duration check](check-srt-cue-end-against-media-duration.md).

1. Read the voiceover's actual start and the scene's end on the same edit timeline. Subtract the start from the end to find the available time. Don't assume the narration starts on the first frame of the scene.
2. Measure the rendered narration asset you will actually place. For a separate WAV placed at normal speed without trims or padding, [ffprobe](https://ffmpeg.org/ffprobe.html) can report its duration: `ffprobe -v error -show_entries format=duration -of default=noprint_wrappers=1:nokey=1 narration.wav`. If the editor trims, stretches or pads it, use the edited clip's actual occupied span instead. When the duration cannot be verified, leave the result unknown.
3. Add that occupied duration to the narration start. If it lands beyond a required cut, hold the handoff, then shorten the spoken copy, change its placement, or adjust the scene with editor approval. Verify the new render; don't just clamp the SRT end.
4. Check caption alignment separately. Clip duration tells you where the placed audio ends, not where any specific phrase or word ends. For precise per-phrase timing, use alignment against the rendered narration and review it.

| Start on edit timeline | Scene ends | Placed audio duration | Result |
| --- | --- | --- | --- |
| 12.400 s | 15.000 s | 2.240 s | Audio ends at 14.640 s; 360 ms spare |
| 12.400 s | 15.000 s | 2.910 s | Audio ends at 15.310 s; 310 ms over, even if the SRT ends at 14.900 s |

[TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) documents timed transcript and SRT output for supported source audio. Reuse that source SRT for reference if you have it. It doesn't validate a separate narration render or move source-caption times onto a new edit.
