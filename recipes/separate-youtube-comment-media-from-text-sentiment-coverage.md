# Separate YouTube comment attachment coverage from text sentiment

A comment with a GIF or image can express a reaction even when the accompanying text is blank. Counting it as neutral, or assuming the video has no comments, can distort an audience report.

[Invidious issue #6150](https://github.com/iv-org/invidious/issues/6150) is a public client-side example: the reporter could see an image or GIF on YouTube, but it was not displayed in the alternate client. This is not a TubeText bug report.

The [YouTube Data API comments reference](https://developers.google.com/youtube/data/reference/rest/v3/comments), updated December 3, 2026, documents:

- `snippet.imageUrl` for an attached image or animated GIF, when present.
- `snippet.authorProfileImageUrl` for the author's avatar, which is not a comment attachment.
- The attachment link expires six hours after retrieval. An old link that no longer works does not establish that the comment or attachment has been removed.

## Keep three things separate

1. Which comment records were observed, including recorded source, sample scope and time.
2. Whether usable text or independently confirmed media was present.
3. Which content was actually included in analysis.

Use the following states for an external, media-aware observation and a text-analysis input:

| Text observation | Attachment observation | Treatment |
|---|---|---|
| Text available | Unknown | Text can be analyzed; attachment coverage unknown |
| Text available | Image/GIF observed | Text can be analyzed; media meaning is not included |
| Blank or missing | Image/GIF observed | Media-only in the observed representation; do not score as neutral |
| Blank or missing | Not checked or unsupported | Unknown payload; do not turn into a negative finding |
| Blank or missing | Explicitly checked and no attachment observed | No usable payload observed; check source completeness before interpreting |

Do not substitute an avatar for attachment evidence, infer sentiment from a media URL, or preserve expiring signed URLs as permanent references. Handle any permitted retrieval and retention according to the source's policies; recording that an attachment was observed is different from copying the media.

## Example of a coverage-aware report (fictional)

A separate media-aware source observed 100 comment records:

- 80 included text and were analyzed as text.
- 10 had a confirmed image/GIF but no usable text.
- 10 had unknown or unavailable payload.
- 20 of the 80 analyzed texts mentioned a complaint.

Text-analysis coverage: 80/100 observed records = 80%. Complaint share among the analyzed text: 20/80 = 25%. The other 20 records are not neutral. The result does not estimate the opinions of all viewers or even all comments on the video.

If your source is text-only and might omit media comments entirely, you cannot know the first denominator from that export. Report the fetched text sample and attachment coverage unknown, not the fictional 80%.

## Where TubeText fits

[YouTube & TikTok Comments Scraper API](https://apify.com/tubetext/youtube-tiktok-comments-api) documents raw comment rows and optional AI themes and sentiment. Its README describes `includeComments` and a `coverageNote` that explains sampling. It does not document extraction of YouTube comment image/GIF attachments, so a text comment export should not be advertised as full multimodal coverage. For an existing authorized export, use the raw rows and sampling note to understand what is known; a media-aware source would need its own explicit, verified integration.

The table and numbers above are a static example using invented data. No live comment import, attachment download, model run or visual sentiment evaluation was performed.