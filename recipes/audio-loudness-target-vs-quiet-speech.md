# Check quiet speech even when a file meets its loudness target

An interview can meet its whole-file loudness target while a softly spoken answer is hard to understand. A loud intro or backing music contributes to the measurement; reaching the target doesn't establish whether speech is audible in every section.

FFmpeg's [`ebur128` scanner](https://ffmpeg.org/ffmpeg-filters.html#ebur128) reports momentary, short-term and integrated loudness separately. Its [`loudnorm` filter](https://ffmpeg.org/ffmpeg-filters.html#loudnorm) can target integrated loudness, loudness range and peak level. Those controls don't identify a speaker or separate their words from a competing music track.

1. Listen to the exact audio rendition that was sent to transcription, not just the original edit. Pick one expected quiet line and one clear line from the same recording.
2. Compare both at their timestamps. A short-term dip can point you to a quiet section; it isn't evidence of silence or proof that the spoken words were missing. If music masks speech, raising the whole mix raises the music too.
3. If authorized, compare a dialogue-only original track or a corrected mix at the same timestamps. Keep the original filename/version and time base so you can tell whether a transcript change came from audio preparation or another edit. Don't discard the quiet segment or regenerate the whole recording without checking the local evidence.

For a synthetic test, place a loud introduction before a quiet 12-second answer and follow it with a clearly spoken line. A file-level pass must not substitute for checking both lines. The example is illustrative; it does not establish a universal LUFS target or a measured transcription improvement.
