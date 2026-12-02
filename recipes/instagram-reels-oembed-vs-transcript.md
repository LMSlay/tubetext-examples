# Instagram Reel embeds vs. speech transcripts

If the job is to **show the original Reel on a page**, use Instagram’s embed. If the job is to **search what was said or export it to a spreadsheet**, you need a speech transcript. A successful embed only verifies the display step.

## One Reel, two different outputs

A fictional, owned demo has the post caption “New checkout walkthrough.” At 00:04, the narrator says “Choose guest checkout.” The screen shows a “Continue” button.

| What you need | Where to look | Result in this example |
| --- | --- | --- |
| A player on a help page | The public Reel’s embed | The original video appears on the page |
| Searchable speech | A speech transcript | “Choose guest checkout” |
| The button’s exact label | Inspect the video or use on-screen text extraction and review it | “Continue,” not necessarily in the transcript |

[Meta’s Instagram oEmbed reference](https://developers.facebook.com/docs/graph-api/reference/instagram-oembed/) documents `html` for display, not a speech transcript. Its `hidecaption` parameter is a display setting; it does not make speech text appear in the API response.

## Avoid treating a failed transcript as a missing Reel

1. Keep the original Reel URL as the row’s source.
2. Record whether you could display it separately from whether you could get usable speech text. An embed error is not proof that there’s no speech; an empty ASR result is not proof that the link is bad.
3. If you need spoken text from public content you’re authorized to process, [TubeText’s Instagram Reels Transcript](https://apify.com/tubetext/instagram-reels-transcript) documents `transcript` for speech and optional on-screen text extraction. Check the current Pricing tab before running a batch. Keep an embed-only workflow native if you don’t need text.

This is a synthetic example, not an API or Actor run. It does not show frame-accurate timestamps or guarantee text availability.
