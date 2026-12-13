# Check subtitle text in quiet and silent passages

A fluent caption can be wrong even if it looks well timed. Quiet does not mean silent: a filter can remove invented text and also clip real words near the same boundary.

## Review against the exact audio

1. Use the version and audio track that will be delivered. Listen at the original timestamps, including a little before and after the disputed cue.
2. Separate no speech, intelligible quiet speech, meaningful non-speech sound and audio you cannot verify. A speech detector's result or a low waveform is not a listening check.
3. Remove words only when you can verify they were not spoken. Keep actual quiet words, even a short “not.” Preserve meaningful sound descriptions where the caption deliverable requires them. Keep original timing unless there was a separate approved edit.

In a fictional clip, 01:20–01:35 is room tone, followed by a whispered “Don't close it” at 01:36. A subtitle credit invented during the room tone should be removed after listening. The whisper should stay. If an offscreen knock matters to the scene, preserve an accurate sound annotation rather than turning it into speech. If the audio is missing or the wrong edition, leave the cue unresolved.

[A Quill issue](https://github.com/woosublee/quill/issues/960) describes unexpected text in quiet passages in a command-line test, not a confirmed app-wide result. [A separate Omi change](https://github.com/BasedHardware/omi/pull/27464) reports fewer invented segments in a lab replay at the cost of some genuinely spoken faint words. Neither is a transferable threshold or a performance guarantee.

The [TubeText Any Video schema](https://apify.com/tubetext/any-video-podcast-transcript/output-schema) documents draft timestamped text and an optional item-level status. Use them as review inputs for authorized recordings, not proof of what happened in an individual interval. [W3C's captions guide](https://www.w3.org/WAI/media/av/captions/) discusses meaningful non-speech information. This is a static editorial checklist, not a model test or accessibility certification.
