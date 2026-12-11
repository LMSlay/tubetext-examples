# Review spoken captions and screen text separately before burning in a Reel

A thumbnail, post caption, spoken transcript and on-screen sticker can all say different things without any being wrong. If you burn the wrong one into a video, the error is harder to undo. A [published clip-quality review](https://github.com/FujiwaraChoki/supoclip/blob/main/docs/clip-quality-review-2026-11-21.md) illustrates why it helps to verify both the spoken caption and what the clip actually shows.

## Identify what each field can establish

The [TubeText Reels output schema](https://apify.com/tubetext/instagram-reels-transcript/output-schema) documents `timestampedText` separately from optional `onScreenText`. The latter is text detected in the video, such as subtitles, titles or stickers, and is not a per-cue timed OCR output. A matching phrase there can help you find a passage, but it doesn't establish when or whether it was spoken.

| Evidence | Use it to check | Don't assume |
|---|---|---|
| Timecoded speech text from the same edit | Where to listen for the words | Every word is correct |
| Visible text in a checked frame | What appears on screen at that point | The speaker said it, or it is in the same language |
| Untimed screen-text export | Which overlays may deserve review | A particular line belongs at a given timestamp |
| Original clip video/audio | Scene, speaker and exact timing within the export | Another crop or cut uses the same timeline |
| Post caption or source description | Context when explicitly attributed | Proof of what is said or shown in the clip |

## Before export

1. Match the source and edit. Map caption times to the exported clip (subtract the start offset only for an unretimed contiguous trim). If the edits differ or the offset is unknown, stop until you can check the rendered clip.
2. For a potential disagreement, listen to a short window and inspect the frames. Classify the overlay as same-language dialogue text, translation, title, sticker or other overlay before using it. A conflict is a review cue, not permission to overwrite speech with OCR. If an obscured word can't be confirmed, retain the uncertainty.
3. Check visual claims in the headline against the exported frames, not the narration alone. A clip talking about a product doesn't necessarily show it. Preview the final render so overlays and burned-in subtitles remain legible.

### Fictional checks

| Situation | Action |
|---|---|
| Same edit, aligned dialogue overlay differs from speech text | Review audio and frames |
| Overlay says “Save for later” while speaker gives a recipe | Keep the spoken caption separate |
| OCR line has no checked position in the clip | Use as a search hint only |
| Overlay is a translation | Preserve it as a separate language |
| Neither speech nor OCR is available | Don't invent words |
| Caption track came from a different edit | Hold and reconcile |
| Headline claims a visual demonstration, but frames weren't checked | Hold the headline |
| Frames were inspected and disagree with the headline | Rewrite it to match the footage |

These checks used fictional inputs. They do not claim that the Actor exports reference frames, detects wrong subtitles automatically or has been run on the cited clips.
