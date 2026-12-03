# Spot a transcript that looks complete but skips the middle

I maintain TubeText. This is a static review example, not an Actor run or an automated quality guarantee.

A first cue near the start and a last cue near the end prove neither continuous coverage nor accurate words. In a [separate project's public report](https://github.com/dzivkovi/video-intel/issues/329), a single-shot transcript was flagged partial because most of the dialogue was missing from a long middle interval. The author reported that an existing caption track recovered the missing coverage. Those results apply to that report, not to TubeText or every source.

**Check both missing intervals and suspiciously long cues.** With one track at a time, sort valid cues by start time and track the latest end seen so far. A cue beginning after that end leaves an uncovered interval; overlapping cues do not. The [WebVTT spec](https://www.w3.org/TR/webvtt1/) permits overlap. This time-only check still misses a short generic sentence stamped across a long stretch of speech.

| Synthetic 20-minute source | What the timeline tells you | What to check next |
| --- | --- | --- |
| Cue ends at 04:00; next starts at 17:00 | 13 minutes with no cue | Listen at several points; a silent break and missing speech are different |
| One short caption spans 04:00 to 17:00 | No clock gap in that interval | Compare the cue text with speech around 06:00, 10:00 and 15:00 |

If dialogue is missing, check an existing authorized caption track for the **same edit and language** before repeating the expensive step. Keep source and coverage status separate. Captions may recover speech without recovering on-screen text or speaker attribution. Leave unsupported intervals marked partial; matching cue counts alone do not prove a repair.

[YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast/input-schema) documents optional raw segments and SRT, a creator-caption preference, and a separate AI fallback setting for videos without captions. The timing fields can support a downstream review; none is a guarantee of complete coverage. If you already know the missing interval and need to splice a repair, use [the source-time repair checklist](repair-transcript-gap-with-source-time.md).
