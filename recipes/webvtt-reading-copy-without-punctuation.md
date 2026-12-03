# Make a readable copy of WebVTT captions without inventing punctuation

If the timed captions reach the end of the recording but the text export is one enormous paragraph, check the export before generating captions again. Keep the original [WebVTT](https://www.w3.org/TR/webvtt1/) file for playback and timestamps. Create a separate reading copy by inserting blank lines, rather than adding periods the original track never contained.

## Worked example: cap each block and start one after a pause

The code expects an already parsed sequence of `(start_ms, end_ms, plain_text)` cues. Use a WebVTT parser to extract cue text; don't treat the header, cue settings, styling or notes as dialogue. For this fictional Greek example, break after three cues or before a gap of 2.5 seconds. These are layout settings, not claims about sentence boundaries.

```python
def reading_blocks(cues, max_cues=3, gap_ms=2500):
    blocks, block = [], []
    for cue in cues:  # cues already parsed and ordered by start time
        start, end, text = cue
        if block and (len(block) >= max_cues or
                      start - max(c[1] for c in block) >= gap_ms):
            blocks.append(block)
            block = []
        block.append(cue)
    if block:
        blocks.append(block)
    return blocks


cues = [
    (0, 800, "αυτό είναι"),
    (800, 1400, "ένα μικρό"),
    (1600, 2200, "παράδειγμα"),
    (2300, 3000, "χωρίς σημεία"),
    (6600, 7400, "και μετά"),
    (7500, 8200, "το τέλος"),
]
blocks = reading_blocks(cues)
assert [len(b) for b in blocks] == [3, 1, 2]
assert [cue for block in blocks for cue in block] == cues
for block in blocks:
    print(f"{block[0][0] / 1000:.1f}s:", " ".join(c[2] for c in block))
```

The checked output was:

```text
0.0s: αυτό είναι ένα μικρό παράδειγμα
2.3s: χωρίς σημεία
6.6s: και μετά το τέλος
```

The cue count, order and original cue strings are unchanged before layout. If one cue is already very long, use visual word wrapping in the reading view; the cap limits cues, not characters. For rolling captions that repeat words across cues, verify the source first and keep any deduplication separate from this formatting step. A last timestamp close to the end is a useful sanity check, not proof that all speech was captured.

For an authorized supported public video lacking a usable subtitle file, [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast) documents timed and SRT outputs. If the existing captions are usable, format them instead of re-transcribing. The Python example uses synthetic cues only; no video, Actor or AI was run.
