# Reflow a subtitle without moving its replay timestamp

A line break for readability is different from a new point to seek to. If words still belong to one timed cue, move the line break within that cue. Keep the original start and end. If you need a new replay row that starts at a particular word, use an onset you can verify in the source audio.

**Synthetic example:** One cue spans 05:58.000–06:01.500: “When it rains, we wait. Then we start.” The display can put “Then we start.” on a new line without changing the timing. That does not make the new line a separate seek target. If you have only the cue’s outer timestamps, use 05:58 as the coarse replay point, or listen to find and verify the word onset. Do not estimate a time by dividing the cue duration by its word count.

| Need | Keep or change |
| --- | --- |
| Easier-to-read subtitle | Break at a natural phrase boundary inside the original cue; keep source time and words |
| New timed cue or replay row | Confirm the source audio onset; keep source cue ID and distinguish verified word timing from a coarse cue start |
| Searchable translated reading copy | Keep it separate from the raw alignment; link the translation to the original cue rather than giving translated words invented source times |

When you split a WebVTT cue, recheck any inline timestamp tags. They must be strictly inside that cue and increasing. A tag that becomes equal to the new start is not valid as an inline timestamp in that new cue. Check the resulting replay boundaries in the actual player rather than assuming the newline controls playback.

See [DCMP Captioning Key: text and line division](https://dcmp.org/learn/captioningkey/597DCMP), [WebVTT](https://www.w3.org/TR/webvtt1/), and [YouTube’s caption-editing guide](https://support.google.com/youtube/answer/2734705?hl=en). This example is synthetic; no Actor, caption editor or player was run.
