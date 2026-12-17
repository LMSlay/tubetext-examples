# Verify subtitle line wrapping without changing cues

Wrapping is a layout change, not a transcription or timing change. Use the same approved cue list before and after the wrap, and verify both the exported file and the target player.

| Synthetic cue | What should survive |
| --- | --- |
| `Sign in before the test starts.` | Same words, order and punctuation; wraps only at a safe word boundary. |
| `Use transcontinentalTestIdentifier now.` | The long identifier stays intact; flag it if it still does not fit. |
| `今天開始測試，請確認字幕。` | No lost characters, inserted spaces, broken graphemes, or awkward punctuation boundaries. |
| WebVTT cue with the visible text `A & B` | Measure the parsed visible text, not the length of its escaped representation. |

1. Record each cue's identifier if present, start/end times, text, and relevant style or positioning. For this reflow-only test, preserve cue count and timings, including intentional overlaps.
2. Parse the written SRT/VTT and compare the payloads. For the spaced fixtures, remove **only** new line breaks inserted at existing word spaces when comparing text. For the no-space fixture, remove those line breaks without adding spaces. Don't remove markup or existing semantic boundaries just to make a test pass.
3. Apply a chosen line-length limit as a warning threshold, not proof of fit. Render or play the final result with the intended font, display width, and player settings. A few long words can overflow; a fixed count also cannot substitute for language-aware wrapping.
4. Report file integrity separately from visible fit. If one token is too wide even by itself, resolve the display issue with the approved layout or flag it for review; don't split identifiers or change cue timings silently.

This is a static checklist motivated by [Ai_Mentor #1085](https://github.com/akash-gupta343/Ai_Mentor/issues/1085). No app, device, or renderer was run.
