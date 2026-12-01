# TikTok photo slideshow has no transcript: check the media type first

A short TikTok share link can point to a video or a photo post. If you're authorized to process it, check the destination before sending it to a speech-transcription workflow. In a [documented importer failure](https://github.com/norish-recipes/norish/issues/791), a short link resolved to a photo post and three video retries did not help.

- **Video with speech:** use captions or speech-to-text for the spoken words. Text visible only in the frames needs visual inspection or OCR, even when a speech transcript succeeded.
- **Photo slideshow:** preserve each image's order and read the visible text from that image. Keep the author’s post description separate. A soundtrack or author-provided image description is not a transcript of the words printed on the slide.
- **Media unavailable:** record the reason or mark the type unknown. For a photo post, ask for authorized original images rather than turning a video-download failure into a speech retry.

## A small evidence check

In a fictional three-slide carousel, slide 1 says “20% off,” slide 2 contains no legible terms, and slide 3 says “new buyers only.” The post description only says “Weekend promotion.” The useful reading copy is “20% off for new buyers,” citing slides 1 and 3. Do not invent an end time or attach a video timestamp to a still image. Keep the source link and label any unverified text as unknown.

## Choose the TubeText workflow by output

[TikTok Transcript](https://apify.com/tubetext/tiktok-transcript) documents photo slideshows as a `no_transcript` case. [Video Breakdown AI’s input schema](https://apify.com/tubetext/video-breakdown-ai/input-schema) does list photo slide and short share links for visual analysis. That input support is not a promise of one ordered OCR row per slide, an exact text inventory, or an editable recipe. If those are required, verify against the authorized originals and keep a separate, numbered evidence list. Check the [current pricing](https://apify.com/tubetext/video-breakdown-ai/pricing) before any run.

See TikTok’s [Photo Posting API reference](https://developers.tiktok.com/docs/en/content-posting-api-reference-photo-post) for how images, description and optional music are represented. The carousel is synthetic; neither the issue's link nor an Actor was run for this guide.
