# n8n says a YouTube input was not linked, but the transcript is there

I maintain TubeText. This note uses a synthetic response passed to the classifier from our [YouTube + TikTok template](../n8n/youtube-tiktok-transcripts.json). It does not establish how often the Actor returns this response shape.

**Check the existing result before running the video again.** `input_result_not_linked` means this classifier did not find the exact input string among the returned `input` or `url` fields. It does not, on its own, mean there was no transcript.

| Requested link | Returned row | What to check |
| --- | --- | --- |
| `youtu.be/abcdefghijk?t=83` | `youtube.com/watch?v=abcdefghijk`, `videoId: abcdefghijk`, `status: ok`, transcript present | Same single-video ID. Keep the original link as the request record and use the transcript already returned. |
| `youtube.com/watch?v=lmnopqrstuv` | No row with that ID | Still unresolved. Inspect the same run and its saved output before deciding on a retry. |

In the synthetic check, the short-link transcript reached the success branch and its input also appeared in diagnostics. Adding the exact original input to the same synthetic return row removed only the short-link diagnostic. This was a classifier check, with no Actor run or n8n deployment.

For an ordinary single-video input, compare the exact URL first, then the confirmed [returned video ID](https://apify.com/tubetext/youtube-transcript-fast/output-schema). Do not use this shortcut for a playlist, channel, Clip ID, or TikTok link. Matching an ID only identifies the row. Separately check its status and whether the transcript is present. A link's `t=83` is a seek point, not an instruction to transcribe only from that point.

If your summary should follow the caption language, read `language` from the raw Actor response. The template's final formatter does not explicitly assign that field. Leave any user-selected summary language separate, and do not assume the requested caption preference was the one returned.
