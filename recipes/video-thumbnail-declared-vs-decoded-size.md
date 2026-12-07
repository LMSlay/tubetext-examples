# Verify thumbnail pixels before reusing a video cover as a large preview

A video thumbnail URL is a reference, not a measurement. A name like `maxres.jpg` or a width field from an old export doesn't establish what the URL serves now. Inspect the actual image before using it in a page, asset catalog, or creative brief.

[YouTube's thumbnail API reference](https://developers.google.com/youtube/data/reference/rest/v3/thumbnails) describes the variants that may be available; not every item has every variant. [Google's Discover documentation](https://developers.google.com/search/docs/appearance/google-discover) recommends large, representative images at least 1,200 pixels wide with large previews enabled; it also recommends a suitable 16:9 crop. A social card or an `og:image` declaration is not a guarantee that Discover will show that image.

## Three generated images, measured offline

| Asset | Claimed width in the example manifest | Decoded size | Decision |
| --- | ---: | --- | --- |
| `a-maxres.jpg` | 1280 | 480 × 270 | Do not count as a large image. Find a different authorized source. |
| `b.jpg` | Not specified | 1280 × 720 | Meets the example's size and crop check; rights and visibility still need checking. |
| `c-wide.jpg` | 1600 | 1600 × 400 | Wide enough but 4:1. Preview a crop; a native-size 16:9 crop cannot keep 1,200 horizontal pixels at this height. |

1. For an image URL you are allowed to use, check the final URL, response type and successful image decoding. A 200 response could be a placeholder or an HTML fallback. Log the dimensions of the actual image, not CSS size or a requested width.
2. Check that it is the right artwork for the exact asset and that the crop still shows the subject. Avoid enlarging a low-resolution source just to clear a numeric check.
3. For your own site, confirm its preview directives and representative image separately. Measure actual Discover impressions only in the applicable Search Console report if available; do not infer them from social previews.

[TubeText Podcast & Video Transcript](https://apify.com/tubetext/any-video-podcast-transcript) documents optional `thumbnail` metadata on supported video rows when the source provides it. Treat it as a link to verify; it does not promise dimensions, reuse rights or Discover visibility. The examples used locally generated JPEGs only; no Actor or paid request was run.
