# Shorten multilingual caption previews without breaking a grapheme

A short caption preview is not a replacement subtitle. Keep the original timed cue and store the preview separately. If a preview is cut at a UTF-16 index or a byte offset, it can split a Hindi conjunct, a base letter and its accent, or a joined emoji. [Clipy #985](https://github.com/clipy-recorder/clipy/issues/985) shows this happening in Hindi.

## Fit the preview to the real limit

1. Decide what the limit measures: UTF-8 bytes, UTF-16 code units, grapheme clusters, or actual drawn width. These are different limits. For example, one flag emoji is typically one grapheme but uses several code units and bytes.
2. If the full text fits the required storage limit, keep it unchanged. If it doesn't, first reserve space for the ellipsis or other suffix. Walk the text by [Unicode extended grapheme clusters](https://www.unicode.org/reports/tr29/#Grapheme_Cluster_Boundaries). Append the next **whole** cluster only if it still fits with the suffix. If no cluster fits, use an empty preview or the suffix alone according to your UI; never emit half a cluster. In JavaScript, use a runtime with `Intl.Segmenter` and grapheme granularity rather than a raw slice, spread, or regular expression that splits on code points.
3. Keep styling out of the string you cut. Parse cue markup before building a plain-text preview; apply any preview formatting afterward. For two runtimes, compare representative results using the same Unicode segmentation policy rather than assuming their versions behave identically.
4. Read the preview in the actual app at the real font, width and script direction. A complete grapheme can still render incorrectly without the right font or shaping; drawn width cannot be inferred from character count. Set wrapping/overflow separately.

## Try a fictional fixture

With a 3-code-unit cap, `A👍🏽B` does not fit. Reserving one code unit for `…`, the prefix can keep `A`, but not the complete skin-tone emoji, so the result is `A…`. Preserve `A👍🏽B` in the original timed cue. Also test Hindi conjuncts such as `क्ष`, a decomposed accent like `é`, flags, and mixed-direction text using the actual renderer.

When previewing [TubeText Reels results](https://apify.com/tubetext/instagram-reels-transcript/api), retain the original SRT or segment fields. Don't reuse preview text to generate word times or publish the shortened text as the full transcript. The examples are synthetic string checks, not a player, font or native TubeText wrapping test.
