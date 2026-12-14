# Verify which repeat a timed lyric came from

When the same words occur twice, a text match can be right about the words and wrong about **which occurrence the audio captured**. This is especially easy to miss when you align a short timed excerpt to the full song's untimed lyrics.

## Pin the clip to the source before aligning

1. Identify the source audio revision and the clip used to produce the timed words. Record the timebase and where the clip starts in that source. Use an offset only for a continuous, unretimed clip. If it was stitched or sped up, use its verified edit map instead.
2. Mark every plausible occurrence of the repeated phrase in the lyrics. Look for a unique nearby phrase or a verified section boundary in the **same audio revision**. Listen before and after the timestamp, not just to the words shared by every repeat.
3. If the audio proves a particular occurrence, export that timing as measured. Keep intervals filled by interpolation separate from measured evidence. If more than one occurrence still fits, leave the line unaligned or mark it for review; don't assign the first occurrence just because it is the first text match.
4. Check chronology against the source independently. If one timestamp jumps ahead or backwards, isolate and replay it; don't let that one value discard the rest of the valid section or silently reorder the lyrics.

## A small fictional example

The untimed lyrics contain “red bell rings” twice. The first is near 00:23 and the second near 01:16 in the approved recording. A clip starting at 01:14 has the phrase at local 00:02. Its next clear line is “blue lantern falls,” which the verse sheet places only after the second occurrence. Replay 01:16 in the final recording and check the neighboring line before assigning the later lyric.

If you only received the three repeated words and do not know the clip offset or surrounding audio, both occurrences are plausible. Even if a tool labels the word times “measured,” that measures the clip's speech timing, not the correct line in the full lyric. Knowing the overall song duration can help reject impossible intervals, but it cannot identify an occurrence on its own.

Before delivery, seek to the moments the exported file claims and check the phrase plus a neighbor in the final player. Review any zero-length line before exporting; it may represent absent timing evidence, not a line spoken at that instant.

[lacing #248](https://github.com/reeleehq/lacing/issues/248) records a partial-transcript mismatch and a separate out-of-order timestamp problem. Its [pinned alignment implementation](https://github.com/reeleehq/lacing/blob/a3d9cdda9d318e38e10dea09b98f094a0314615b/lacing/align.py#L271-L365) and [Python's tie behavior](https://docs.python.org/3/library/difflib.html#difflib.SequenceMatcher.find_longest_match) show why a deterministic match is not necessarily the correct occurrence. This is a check you can perform on authorized media, not a claim about every aligner or a reason to reprocess the whole song.
