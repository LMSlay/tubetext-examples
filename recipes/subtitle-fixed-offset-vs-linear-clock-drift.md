# Is the whole subtitle track late, or does the timing drift?

If the first subtitle is late by half a second and a later one is late by much more, shifting every cue by half a second won't fix the track. Compare the same audible landmarks in the subtitle source and in the exact video version you plan to deliver.

Use an early and a late landmark to estimate a mapping, then hold back a middle landmark to check it. Work in milliseconds; record each pair as `(caption_time, video_time)`. Choose identifiable moments rather than assuming a cue must begin at the exact first syllable.

| Synthetic caption anchors | Corresponding video anchors | Result |
|---|---|---|
| 10,000 / 300,000 / 590,000 | 10,400 / 300,400 / 590,400 | Add 400 ms throughout |
| Same anchors | 10,420 / 301,000 / 591,580 | Scale by 1.002, then add 400 ms; middle fits |
| Same anchors | 10,420 / 303,000 / 591,580 | Same end-to-end fit, but middle still misses by 2,000 ms |

```python
from fractions import Fraction as Q

def fit(points):
    (c0, v0), (c1, v1), (c2, v2) = points
    scale = Q(v2 - v0, c2 - c0)
    shift = v0 - scale * c0
    residual = v1 - (scale * c1 + shift)
    return scale, shift, residual
```

In the second example, a flat +420 ms fixes the first anchor but leaves the last one 1,160 ms early. In the third, don't apply one global fix: check for a cut, speed change, or a mismatched landmark. Use additional anchors on either side of any suspected edit. Zero residual at three points is a check, not proof that the whole file matches.

[FFmpeg's timestamp options](https://ffmpeg.org/ffmpeg.html) distinguish a fixed input offset (`-itsoffset`) from timestamp rescaling (`-itsscale`). The mapping above is diagnostic math, not a promise about the combined effect of those flags in any particular muxer. If you retime a copy, keep the original, map cue starts and ends, and verify multiple output points in the target player.

[TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast) is an option for exporting captions for accessible source videos; those timestamps still belong to the source version. The three fixtures above were checked as synthetic arithmetic, not a live video, FFmpeg conversion, or Actor run.
