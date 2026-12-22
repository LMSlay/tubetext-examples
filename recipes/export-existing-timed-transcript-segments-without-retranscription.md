# Export existing timed transcript segments as SRT or WebVTT

If you already have sentence text and exact time intervals for an authorized recording, creating a subtitle file is a formatting task, not another speech-recognition job.

[Clipy issue #110](https://github.com/clipy-recorder/clipy/issues/110) describes this need for locally stored recording segments: the creator wants companion subtitle files for playback or editing. The issue is a local product request, not evidence that Clipy accepts an external transcription service.

## Choose the least expensive action that preserves the timing

- Already have a stored SRT or VTT? Retrieve that file without running transcription again.
- Have authorized segments with numeric `start`, `duration` in seconds and `text`? Convert locally, using the same media cut and time origin.
- Have only a display transcript such as `[01:32] ...`? It does not establish the exact end time or millisecond precision. Locate the original segments or approved subtitles before considering another transcription.
- No text/timings? Record the missing input. A successful export must not invent speech or timing.

For a new, authorized media job, [TubeText Any Video & Podcast Transcript](https://apify.com/tubetext/any-video-podcast-transcript/input-schema) documents `includeSrt`, `includeVtt`, and `includeSegments` (each off by default). Segment rows contain `start`, `duration`, and `text` in seconds. Enable the formats needed before the run. This does not document importing proprietary local recording containers such as AREC.

## Small offline conversion example

This example uses a plain, single-line, unstyled segment contract. It does not support arbitrary embedded markup, speaker position, proprietary formats, or subtitle editor compatibility. Preserve raw source rows and do not silently remove overlapping cues; [WebVTT](https://www.w3.org/TR/webvtt/) permits overlapping time intervals, but target editor handling must be checked.

```python
from decimal import Decimal, ROUND_HALF_UP
from html import escape

def time_ms(value):
    n = Decimal(str(value))
    if not n.is_finite() or n < 0:
        raise ValueError("invalid time")
    return int((n * 1000).quantize(Decimal("1"), rounding=ROUND_HALF_UP))

def stamp(ms, sep):
    h, rest = divmod(ms, 3600000)
    m, rest = divmod(rest, 60000)
    s, frac = divmod(rest, 1000)
    return f"{h:02d}:{m:02d}:{s:02d}{sep}{frac:03d}"

def cues_from_segments(segments):
    out = []
    for index, row in enumerate(segments, 1):
        try:
            start = Decimal(str(row["start"]))
            duration = Decimal(str(row["duration"]))
            if not start.is_finite() or not duration.is_finite() or start < 0 or duration <= 0:
                raise ValueError("invalid interval")
            a, b = time_ms(start), time_ms(start + duration)
            if b <= a:
                raise ValueError("interval vanished after rounding")
            t = row["text"]
            if not isinstance(t, str) or not t.strip():
                raise ValueError("empty text")
            if "\n" in t or "\r" in t or "-->" in t:
                raise ValueError("needs format-specific text handling")
            out.append((a, b, t))
        except (ValueError, KeyError, TypeError, ArithmeticError) as exc:
            raise ValueError(f"segment {index}: {exc}") from exc
    if not out:
        raise ValueError("no usable segments")
    return sorted(out, key=lambda cue: cue[0])

def render(cues, vtt=False):
    sep = "." if vtt else ","
    blocks = []
    for i, (start, end, text) in enumerate(cues, 1):
        times = f"{stamp(start,sep)} --> {stamp(end,sep)}"
        blocks.append(times + "\n" + escape(text, quote=False) if vtt else f"{i}\n{times}\n{text}")
    return ("WEBVTT\n\n" if vtt else "") + "\n\n".join(blocks) + "\n"
```

Try two fictional rows:

```python
segments = [
    {"start": 0, "duration": 1.25, "text": "你好"},
    {"start": 3661.234, "duration": 2.008, "text": "Later"},
]
cues = cues_from_segments(segments)
print(render(cues))
print(render(cues, vtt=True))
# Save desired output as UTF-8, with the correct .srt or .vtt extension.
```

The first cue starts at 00:00:00,000 (zero is valid). The second starts at 01:01:01,234 and ends at 01:01:03,242 in SRT; VTT uses a period instead of a comma.

Before delivering, check the first cue, a cue after one hour, the final cue against actual media duration, the original Unicode text, and any overlap in the target player. Missing starts, null times, zero duration, sub-millisecond intervals that collapse after rounding, non-finite times and unsupported multiline text must be explicitly handled instead of generating plausible-looking but wrong subtitle files. Do not claim that a synthetic export validates the playback of a real recording.

This is an offline illustrative conversion only. It does not call an Actor, upload private recordings, measure ASR quality or guarantee compatibility with a particular player/editor.