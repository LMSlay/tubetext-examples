# Verify Japanese subtitle text and timing before retranscribing

A subtitle file can open normally and still lose characters or start sentences too early. Check the recognized text, the exported cues, and the playback times separately. These checks tell you whether to re-export, repair timing, or revisit speech recognition.

## A real failure to watch for

In [CrispASR #668](https://github.com/CrispStrobe/CrispASR/issues/668), a tester reported that Japanese decoder text contained intact words that were missing characters in the exported SRT. One run produced just two cues for a recording of about 12 minutes. Another kept much more of the text but placed cues far ahead of or behind the reported alignment timestamps. Those alignment timestamps are useful for diagnosis; they aren't independent audio ground truth. The [merged change and validation notes](https://github.com/CrispStrobe/CrispASR/pull/670) distinguish replaying saved JSON through the formatter from running fresh recognition. A merged change doesn't prove that your installed version includes it.

## Check each layer

1. **Preserve the source.** Save the decoded text, any word or segment timestamps, the exact audio track and media revision, and the exported SRT. Use a Unicode-aware reader. Compare a few known words and numbers in the decoder text and the exported cues. Valid UTF-8 only proves the exported bytes can be decoded, not that the characters survived.
2. **Check the cues.** Look at the first, middle, and last speech, and both sides of a long pause. Check for missing characters, missing text near the end, one cue spanning several sentences or a long silence, or a burst of repeated tokens. Treat unusually long cues as a reason to inspect, not as automatic proof of bad recognition.
3. **Check timing against the actual audio.** Replay the intended track and note where selected words begin or end. Verify the exported cue times against those points using your delivery tolerance. Sample several places so an early cue and a late cue cannot average to zero. Don't replace missing anchors by distributing sentences across time according to character count.
4. **Fix the layer that failed.** If the decoded text and timing anchors both hold up, re-export from that data and retest playback. If the text is correct but the timing doesn't hold up, repair or realign the affected range before publishing timed captions. If the saved decoder text itself is wrong, correct or re-recognize the affected audio only as needed. Keep unrelated reviewed cues and avoid rerunning the whole file merely because the export is bad.

## Fictional checks

| Evidence | Decision |
| --- | --- |
| Decoder has `緑茶をお願いします。`; SRT has `茶をお願いします。` | Investigate text loss between decoding and export. If anchors check out, re-export and compare again. |
| Audio anchors are 12 s and 42 s; matching captions start at 8 s and 46 s | Check both errors: 4 s early and 4 s late. The signed average of zero is misleading. |
| SRT parses and most cues look normal, but the last spoken sentence is missing | Compare the last audio, decoded segment, and final cue before approving the file. |
| Saved text has a long repeated syllable that isn't on the track | The decoder output needs correction; changing subtitle formatting alone won't fix it. |

These examples are fictional. The checklist doesn't require TubeText, prescribe an engine or beam setting, or assume any model produces reliable word-level Japanese timing.
