# Verify the first spoken word after adding audio pre-roll

If a transcription misses a word at the very beginning, adding silence can help diagnose a startup issue. It does not restore sound missing from the source, and any timestamps produced for the padded copy must be mapped back before they are used against the original.

## Compare matching inputs

Keep the original unchanged. Use a clip you own with a known opening phrase, such as “Marker one,” and create a second copy that differs only by a measured silent prefix. Keep the recognizer, language and settings the same. Record the prefix duration rather than relying on a rounded display or assuming an encoding pipeline added exactly the requested duration.

| Synthetic case | What to verify |
| --- | --- |
| Source starts with intact speech at 0 ms; add a 500 ms prefix. | Listen for the first word in the original. If the padded run detects it, check both the word and its mapped interval. A padded interval of 500–720 ms maps to 0–220 ms in the original. |
| Source has real opening silence; then add a 500 ms prefix. | Preserve the real silence. A padded interval of 650–870 ms maps to 150–370 ms; it should not be forced to 0. |
| First sound was clipped before recording began. | The padded copy still lacks those samples. A plausible word in the transcript is not proof of recovery. |

For both cue edges use **original time = padded time − added prefix**. Inspect any negative, reversed or out-of-range times rather than silently clamping and marking them correct. Check a later cue too, so an apparent fix of the first word does not hide an offset in the rest of the transcript. If the service returns only text, validate wording and mark timing unverified; do not invent a word interval.

A [public recognition issue](https://github.com/Xsysrith/VesperASR/issues/1) describes an engine-specific startup observation. These numbers are synthetic arithmetic examples, not a test of that engine, a recommended universal pad length, or a claim that TubeText has the issue or fixes it.
