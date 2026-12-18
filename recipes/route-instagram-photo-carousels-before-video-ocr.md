# Route Instagram photo carousels before running video OCR

A video downloader can return “No video formats found” for a photo carousel even when there are images worth reading. A mixed feed should record what was available before deciding which work to run. A post URL by itself is not a reliable media type.

1. On an authorized post, check the media or the documented attachment metadata. Choose a route for verified video, still images, or a mixture. When the media is unavailable, mark it unverified instead of assuming there was nothing to read.
2. For confirmed photo slides, use an image OCR tool that accepts the original permitted images. Keep the slide order and record each slide as text found, inspected with no text, or unavailable. A cover thumbnail is evidence for one image, not coverage of the entire carousel.
3. For a confirmed public Reel, [TubeText Instagram Reels Transcript](https://apify.com/tubetext/instagram-reels-transcript/input-schema) documents optional frame text. Use it on the Reel path only; do not substitute a Reel OCR result for still-image slides. Check [pricing](https://apify.com/tubetext/instagram-reels-transcript/pricing) before starting a new run.
4. Keep each attachment's route and outcome alongside the post caption. If a carousel has an image and a video, record each separately. Do not rerun all attachments just because one couldn't be read.

| Fictional input | Expected record |
| --- | --- |
| Two-image carousel, one image unavailable | One image inspected; one unavailable. Not “no text in post.” |
| Cover image only from a three-slide carousel | Slide coverage unknown; cover reviewed only. |
| Confirmed Reel with video | Reel route; no inferred photo coverage. |
| Mixed attachment post | Separate image and video results in attachment order. |
| Unknown media and no video formats | Unverified; no transcript or OCR claim. |

[An open tool-sommelier report](https://github.com/ApenasGabs/tool-sommelier/issues/14) describes images skipped after a video-only download step. These examples explain the routing check; they do not reproduce that app or imply TubeText supports photo carousel extraction.
