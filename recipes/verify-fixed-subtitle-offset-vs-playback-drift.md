# Tell a fixed subtitle offset from playback drift

Before shifting every line in an SRT file, measure how far the cues lead or lag at the beginning, middle and end. A constant offset and a growing error need different fixes.

1. Use one authorized video with three unmistakable markers and known cue times. Export the same cues as an external subtitle file and an embedded track. Confirm both refer to the exact same video cut. Select one track at a time and set the player's subtitle-delay control to zero.
2. Record each marker and its cue on the same capture. For each point, subtract marker time from the cue's displayed onset. Negative means the cue appeared early. Keep the units and the sign consistent. Repeat the run and note the capture's precision; don't draw conclusions from differences smaller than you can measure.
3. Compare the measurements. For example, −208, −202 and −205 ms are consistent with a fixed early offset within a 20 ms tolerance. −40, −120 and −240 ms suggest drift, but check whether the pattern repeats before calling it a clock or rate problem. A jump after seeking or buffering is a separate case.
4. Repeat on another player with the same media and tracks. If only one delivery path is off, leave the master subtitle file unchanged and investigate that path. If both paths disagree with the source markers, inspect the cut, track timestamps and timing assumptions before adjusting a copy.

[Kodi Tizen #19](https://github.com/Ricrdsson1/kodi-tizen-wasm/issues/19) reports early subtitles and only partial relief from a manual delay. Eight synthetic timing-pattern checks covered fixed offsets, possible drift, variability, near-zero error and missing evidence. No television, container muxing, actual capture or player fix was tested.
