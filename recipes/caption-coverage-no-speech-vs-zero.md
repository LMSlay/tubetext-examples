# Report caption coverage without treating unknown speech as zero

Check the audio and subtitle file against the same edit. A missing subtitle track alone tells you nothing about how much of the clip contains speech. For example, [YouTube lists several reasons automatic captions might be missing](https://support.google.com/youtube/answer/6373554), including overlapping voices or speech it cannot recognize.

| What can you verify? | What to report |
| --- | --- |
| Seven seconds of speech, with no usable dialogue cues covering it | **0% of verified speech time covered** |
| The checked clip has no speech | **Not applicable: no speech** |
| The audio cannot be checked, timestamps are invalid, or the subtitle file belongs to a different cut | **Unknown or invalid input**; fix the source before reporting a percentage |

## Count each second once

In a fictional clip, two speech intervals run from 00:02 to 00:07 and from 00:06 to 00:09. Together they cover seven seconds, since they overlap. Two valid dialogue cues cover 00:01–00:04 and 00:03–00:06. Their combined overlap with speech is 00:02–00:06, or four seconds. Report **4 ÷ 7 = 57.1%**, not the sum of durations for each caption or speaker. For WebVTT, the [cue format](https://www.w3.org/TR/webvtt1/) requires each cue’s end to be later than its start and allows ordinary cues to overlap.

This is a timing check, not a check of the words. A line from one speaker can overlap another speaker’s uncaptioned words and still count toward time coverage. Check speaker attribution, wording, and necessary sound cues separately; [W3C’s caption guidance](https://www.w3.org/WAI/WCAG22/Understanding/captions-prerecorded.html) explains why synchronized non-speech information matters. No media or transcription service was run for this example.
