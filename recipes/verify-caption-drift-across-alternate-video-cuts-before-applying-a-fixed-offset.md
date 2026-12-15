# Verify caption drift across alternate video cuts before applying a fixed offset

A lyric or caption file can line up at the start of a music video and still be wrong later. Aligning the opening does not fix extra dialogue, a shortened intro, or a change in playback rate. Test the cut you are actually delivering before editing the captions.

1. Record the intended edition and the edition the existing captions were timed against. Compare the actual media, not just the title or duration.
2. Pick the same identifiable moments in both cuts: near the start, just before and after each suspected edit, and near the end. Use distinct sounds or visible events; repeated choruses can match the wrong occurrence. Record the time of each matching moment independently.
3. Subtract the source time from the delivery time for each anchor. Write down the sign and decide an acceptable timing tolerance based on the delivery requirements. Do not force a match for content the other cut does not contain.
4. Choose the smallest correction that fits the evidence, and verify actual playback at the anchors after any correction.

| What the anchors show | What to do |
| --- | --- |
| Roughly the same difference throughout | A fixed offset may work. Test cue boundaries and playback at the start and end. |
| Differences steadily grow or shrink through matching material | Check timebase or playback-rate mismatch. Only use a rate adjustment if it also fits anchors in the middle. |
| Differences jump around an insertion or deletion | Prefer an authorized caption track timed to this exact cut. Otherwise review timing and missing or extra content on each side of the edit. |
| Anchors are ambiguous, absent, or contradictory | Collect better matches. Do not apply a global correction yet. |

**Example:** An invented music edit starts two seconds later than the studio version. A matched cue before a spoken interlude is also two seconds later. Two matches after the interlude are both fourteen seconds later. A two-second shift fixes the beginning but leaves the later cues twelve seconds early. Shifting the existing cues also cannot create captions for the inserted dialogue.

Keep the original timing file and label the replacement with its edition. Reuse a track only when authorized, then verify timing and coverage in the destination player rather than assuming an uploaded file is correct.

[Prism issue #842](https://github.com/Yigder/Prism/issues/842) reports an edition with pauses and dialogue that do not match studio lyric timing. This is a user report, not a reproduced bug. [Subtitle Edit timing documentation](https://github.com/SubtitleEdit/subtitleedit/blob/main/docs/features/improve-time-codes.md) distinguishes a constant offset from drift and sudden jumps. The decision checklist was checked on 11 synthetic timelines; no media was fetched or extracted.
