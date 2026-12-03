# Fix subtitle drift after speeding up idle time in a tutorial

If captions line up before a loading screen but arrive late afterward, compare the original recording with the edited export. A constant subtitle offset will move the part that was already correct. [WebVTT timing is relative to the media being played](https://www.w3.org/TR/webvtt1/); use the finished tutorial clock for its delivered VTT or SRT.

## Map the three parts separately

This fictional 18-second recording keeps the introduction and demo at normal speed, but runs eight seconds of idle UI at 4×.

| Source range | Playback speed | Starts in finished tutorial | Ends in finished tutorial |
|---|---:|---:|---:|
| 0–4 s | 1× | 0 s | 4 s |
| 4–12 s | 4× | 4 s | 6 s |
| 12–18 s | 1× | 6 s | 12 s |

For each section, use `output start + (source time - source start) / speed`. If you are building the retime yourself, [FFmpeg's timestamp filter documentation](https://ffmpeg.org/ffmpeg-filters.html#setpts_002c-asetpts) shows how video timestamps can be scaled; the table above describes the final edit, not a command that retimes its audio or captions.

- The 2–3 s cue stays **2–3 s**.
- The 13–15 s cue moves to **7–9 s**. Moving every cue six seconds earlier would break the first one.
- A cue spanning source 3.5–12.5 s maps to **3.5–6.5 s**. Listen across the speed changes before keeping the whole line. If speech was cut or made unintelligible, rewrite or split the cue against what remains rather than relying on endpoint math.

Compare the first word before the change, the first word after it, and one cue that crosses it. Keep the original and retimed files distinct in delivery. If you don't have the edit map, caption the authorized finished export instead of guessing which idle sections changed.

[TubeText YouTube Transcript](https://apify.com/tubetext/youtube-transcript-fast) documents timed exports for supported, authorized public videos. A timed export follows the version analyzed; it cannot infer the editor's speed changes from an older file. The sample numbers were checked with exact rational arithmetic. No rendered tutorial, editor import, or Actor run was tested.
