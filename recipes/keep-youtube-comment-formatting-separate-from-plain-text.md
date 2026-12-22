# Keep YouTube comment formatting separate from plain text

When collecting YouTube comments for research or a timestamped Markdown archive, distinguish the author's original formatting from the text used for sentiment analysis. A crossed-out phrase and an active assertion can have identical plain-text output.

In [yt-dlp issue #16499](https://github.com/yt-dlp/yt-dlp/issues/16499), an April 15, 2026 report describes an exporter losing emphasis and deletion marks. The reported project uses timestamped comments to build a Markdown index. The issue was open when checked on December 22, 2026. It is a general workflow requirement, not a verified TubeText defect.

## Why it matters

Consider these invented comments about a tutorial:

| ID | Author-formatted reading (illustration) | Flattened text |
| --- | --- | --- |
| A | 02:10 ~~The setup fails~~ The setup works | 02:10 The setup fails The setup works |
| B | 02:10 The setup fails. The setup works later. | 02:10 The setup fails. The setup works later. |
| C | 03:45 **Do not skip** the warning | 03:45 Do not skip the warning |
| D | 04:00 The setup fails | 04:00 The setup fails |

A naïve keyword count finds “fails” in three of four comments. With the styling known, only B and D contain an active failure statement; A crosses it out. This is not a sentiment benchmark: the later sentence in B and the context of D still require interpretation. C's emphasis is not by itself a positive or negative vote.

## Keep the representations explicit

Google's [comment resource documentation](https://developers.google.com/youtube/data/reference/rest/v3/comments) distinguishes `textOriginal` from `textDisplay`; the latter can use HTML or plain text according to request settings. Access and quotas apply. Where permitted and available, keep the authored text or structured style annotations separate from normalized analytical text. Treat markup as data, not executable HTML. Store whether formatting evidence was available; don't invent markup where it wasn't.

For a timestamped index, keep mention timestamps and the actual quoted words separate from style metadata. Manually review passages with corrections, negation, or uncertain meaning before quoting or classifying them.

## Where the TubeText Comments API fits

[TubeText YouTube & TikTok Comments API](https://apify.com/tubetext/youtube-tiktok-comments-api) documents comment rows with text, likes, mentioned timestamps, creator and pinned flags, and optional analysis of themes and moments. Its public output documentation does not promise raw authored formatting or style ranges. Use that text for the supported analysis workflow with its coverage notes; do not treat the export as a lossless formatted archive. If styling is essential to your project, verify against a source that provides it before drawing conclusions.

The examples above are static fictional records, not a live Actor test, a measured accuracy result, or a guarantee about a particular comment format.

