# Reconcile Frame.io comment frames before joining a shot-analysis export

A creator described migrating a $45/month review workflow with its old footage and timestamped notes to a replacement. [The creator's account](https://newsletter.blessingadesiji.com/p/i-replaced-a-490-subscription-with) describes storage estimates, not independent proof of savings or completed subscription cancellation. One migration risk is more fundamental than an approval checklist: a field called timestamp might no longer contain seconds.

In January 2026 a [Frame.io developer forum report](https://forum.frame.io/t/comment-timestamp-from-api-different-from-frame-in-downloaded-csv/3134) showed some numeric API comment positions differing from CSV exports by one frame on the same file. A vendor representative explained that the front end and back end calculate frame positions separately, so rounding can diverge. This report is not proof that every comment is affected or that a correction of one frame always works.

## Preserve the source before conversion

The [current Frame.io V4 glossary](https://developer.frame.io/platform/v4/docs/resources/glossary) describes numeric comment timestamp and duration as **frame counts**, and supports timecode strings. Its [migration guide](https://developer.frame.io/platform/docs/resources/migration) describes the frame stamp as one-based. However, the public forum report includes zero and inconsistent one-frame offsets in real responses. Confirm the first-frame convention on your own authorized export rather than blindly subtracting one from every record. Also keep file identity, original timestamp, unit, source vs elapsed clock, timecode start, frame rate/PTS, export/API version and capture time. A missing or contradictory field needs manual reconciliation.

A version stack contains distinct uploaded files; an old note is not evidence about the current cut just because the stack name matches.

## Static fixture (invented files, constant 24 frames/s)

For a synthetic export whose first frame is explicitly calibrated as 1, elapsed start of frame = (frame number - 1)/24. For a separately calibrated zero-based CSV, elapsed start = frame index/24.

| Entry | Scope | Value and convention | Elapsed position | Outcome |
|---|---|---|---:|---|
| A | v1 | 1, one-based frame | 0 s | shot 1 |
| B | v1 | 73, one-based frame | 3 s | shot 2 |
| C | v1 | 72, zero-based frame | 3 s | same position as B, not a second position |
| D | v1 | 74 vs 72 in those same conventions | 3.041667 vs 3 s | flag a one-frame discrepancy |
| E | v1 | 73, unknown convention | unknown | hold |
| F | v2 | v1's B comment | not mapped | different cut |

In this example, shots are [0,3) and [3,6). Exactly 3 seconds belongs to shot 2; 6 seconds is outside the displayed intervals. Unit conversion does not guarantee frame-accurate shot analysis. A real export with variable rate, unknown file start, drop-frame timecode or unconfirmed sample timing needs the correct presentation-time mapping. Do not convert a source timecode by treating its digits as decimal seconds. Preserve the original value and manually inspect discrepancies on the correct version even when the difference appears small.

## Use TubeText for the companion analysis

The [TubeText Shot-by-Shot output](https://apify.com/tubetext/shot-by-shot-video-analysis/output-schema) documents shot number, start/end seconds, framing, on-screen text and spoken words. The [Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) can also provide per-ad creative observations. Use those existing outputs for referenced shots on the same permitted source; keep the external reviewer notes and authoritative source frames separately. Neither Actor is documented as a Frame.io migration, private reviewer export, frame-accurate approval system, or automatic final-cut validator. Do not re-share private notes or upload restricted project material without permission. If the matching frame cannot be established, keep the note unresolved instead of silently attaching it to a nearby shot.

This is a static synthetic reconciliation example, not a live Frame.io or TubeText run. Sources checked 2026-12-23.
