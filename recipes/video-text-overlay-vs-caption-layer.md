# Separate scene text from captions in a video breakdown

If a screen recording shows “Export CSV” and the presenter also says “Export CSV,” keep both pieces of evidence. One confirms what the interface displayed. The other confirms what the presenter said. A caption repeating the same words isn't a third interface label.

## A paper example

| Source time | Evidence | Text |
| --- | --- | --- |
| 00:09.1–00:13.0 | Scene text, button at the top right | Export CSV |
| 00:11.2–00:11.9 | Spoken audio | Export CSV |
| 00:11.2–00:12.0 | Selectable English caption | Export CSV |

For an editor who wants to know when the button appeared, report 00:09.1 in this example. For a verified quote, use the audio around 00:11.2. To check when viewers could read the caption, use the caption's interval. Merging by text alone would lose the different timings and evidence.

## Triaging an uncertain row

1. Play the original and hide the selectable captions. If the words remain, they're part of the image. They could still be burned-in captions. Check placement, styling, when they change, and whether they follow the spoken line before deciding their role.
2. Listen to the same moment and compare the supplied caption track. Don't infer spoken words from a detected label, or classify every word captured by OCR as a screen label.
3. In your export keep media revision, time span, evidence type and the literal text. If you can't separate burned-in captions from other overlays, label the row “visible text, role unverified” rather than guessing.
4. If you're counting interface changes, join consecutive observations of the same button only if its context and location agree; don't merge across a cut just because the same words appear again.

[W3C's caption overview](https://www.w3.org/WAI/media/av/captions/) distinguishes selectable captions from open captions. [Google Cloud's text detection documentation](https://docs.cloud.google.com/video-intelligence/docs/feature-text-detection) describes detected text with frame location and time; [speech transcription](https://docs.cloud.google.com/video-intelligence/docs/feature-speech-transcription) is a separate operation. These references describe evidence types, not the tools used to produce this example.

The example is fictional. No media, OCR provider, or TubeText run was tested. See also [burned-in versus selectable subtitles](burned-in-captions-vs-selectable-subtitles.md) and [brief overlay sampling](video-breakdown-brief-overlay-frame-sampling.md).
