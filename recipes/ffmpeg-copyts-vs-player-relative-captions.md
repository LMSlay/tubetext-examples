# Match captions to the player timeline after FFmpeg remuxing

If every cue is early or late by the same amount after a remux, check whether your cue times are media timestamps or elapsed times from the start of the playable output. A constant offset is a reason to check the timeline before transcribing again.

1. Identify the time origin used by the caption exporter and the actual output file played by viewers. Probe the delivered file, then compare one recognizable spoken line near the beginning and another near the end in the actual player.
2. Check the remux settings. FFmpeg's `-copyts` keeps the input timestamp offset rather than removing it. Combining it with `-start_at_zero` shifts input timestamps toward a zero origin. The output muxer or frame rate mode can still change timestamps, so flags alone cannot prove what the player sees.
3. If both spoken lines have the same offset, rebuild the caption time mapping to the verified player origin. If the difference grows or changes at cuts, inspect discontinuities or timing conversion before applying a single shift.

**Static example:** In a continuous source that starts at media timestamp 50 s, speech at source timestamp 65 s corresponds to 00:15 in an output player that starts that same material at 00:00. Use the observed output timing rather than subtracting 50 s from every caption file by default.

See [FFmpeg's timestamp options](https://ffmpeg.org/ffmpeg.html#Advanced-options). The example is illustrative; it does not assert that a remux or caption export was run.
