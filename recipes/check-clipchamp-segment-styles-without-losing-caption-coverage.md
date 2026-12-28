# Clipchamp: vary text style without losing the spoken-caption track

If your short has a large introductory title, then changes to a quieter text style partway through a sentence, the graphic styling boundary is not necessarily a speech boundary.

Microsoft documents [autocaptions and SRT download](https://support.microsoft.com/en-gb/clipchamp/how-to-use-autocaptions-in-clipchamp) separately from [text and titles placed on the timeline](https://support.microsoft.com/en-gb/clipchamp/how-to-add-text-and-titles-to-a-video). The former provides a caption/transcript workflow; timeline title clips can have their own visual settings. Neither document promises that arbitrary title text or title styling is carried into the SRT export.

## Plan two layers before adjusting the style

For this fictional four-and-a-half-second clip:

| Time (seconds) | Spoken caption source | Visual styling plan |
| --- | --- | --- |
| 0.50–2.10 | "Welcome to the studio." | Opening caption or title style |
| 2.10–4.40 | "This camera is ready." | Transition from opening to regular style at 2.60 |
| 1.00–3.00 | No additional spoken line | Optional top title: "Studio tour" |

Keep the two complete caption cues in the accessible text deliverable. The visual style may change at 2.60 without requiring you to cut or rewrite the second sentence; it is still being spoken. If replacing captions with styled visual assets, preserve meaning and timing, not arbitrary equal-length word splits. A title that isn't spoken is not automatically an extra speech cue; evaluate any essential visual information separately. See [W3C caption guidance](https://www.w3.org/WAI/media/av/captions/).

## Check the preview and export separately

1. Save an unchanged version and download a reference SRT. Before changing designs, verify the actual dialogue, cue start/end and spelling. If Clipchamp already supplies suitable text, there is no reason to buy another transcript.
2. If you use individual text clips for visual emphasis, check their positions before, at and after 2.60. Make sure the outgoing visual layer ends when the new layer starts. If auto-caption text and your manually styled speech text are both visible for the same interval, you can create an unintended double caption. Distinguish an intentional separate title from duplicated speech.
3. If you hide auto-captions in the video preview, preserve the caption/transcript data and check the exported file itself. Microsoft distinguishes hiding from turning captions off in the editor. Verify what actually goes into the MP4 and retain or separately deliver the reviewed SRT for a viewer who needs it. Do not assume a preview toggle proves the file's rendered behavior.
4. Compare the start, styling boundary and end of the exported visual captions against the source audio and the separately downloaded SRT. A gap from 2.60 to 2.85 is a 0.25-second coverage problem, not a different font; two copies of the same speech from 2.60 to 2.85 are a duplicate-visibility problem. Check a still at these positions and listen across the boundary.

This is a static editing checklist, not a tested Clipchamp per-cue formatting workaround. A [TubeText transcript](https://apify.com/tubetext/any-video-podcast-transcript) from a supported and authorized source can provide timestamped text and optional subtitle formats for reference. It does not create timeline titles, preserve Clipchamp style settings, measure word-level animation for every export, or render the edited clip. Check [current pricing](https://apify.com/tubetext/any-video-podcast-transcript/pricing) before any new transcript job.

TubeText Labs maintains the linked Actor. No media, editor, or Actor was run for this example.
