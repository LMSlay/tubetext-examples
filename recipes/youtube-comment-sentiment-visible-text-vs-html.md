# Prepare YouTube comment text for a sentiment export

A comment returned by the YouTube Data API can contain display markup, such as a link around a timestamp. For a text-only analysis, pass the visible words to the classifier. Keep the unmodified response separately if you need to audit what the API returned.

1. For an official `comments.list` or `commentThreads.list` request that you control, ask for `textFormat=plainText` and read `snippet.textDisplay`. When the API supplies `snippet.textOriginal`, keep it as a separately labeled source field. Do not assume that a scraper's field named `text` uses either of those representations.
2. For an existing HTML-format export, parse tagged display text as HTML and keep visible text, including the label on a timestamp link. Do not pass along URL attributes as spoken words or sentiment. Never render raw comment HTML in a dashboard.
3. Preserve plain text as plain text. For example, the less-than sign in “audio < 1s” is part of the message, not a tag. Use an escaping text renderer in any UI. Keep IDs and collection time so a later edit can be audited rather than interpreted as a new comment.
4. If an entry has no analyzable text (for example, a visual attachment with no text), record it separately. Do not label it neutral and silently inflate the denominator.

| Representation | Synthetic sample | Text sent to the classifier |
|---|---|---|
| HTML display | `Loved the intro &amp; <a href="/watch?t=12">0:12</a>!` | `Loved the intro & 0:12!` |
| Plain display | `audio < 1s & quiet` | `audio < 1s & quiet` |

This example was checked locally with synthetic strings. It did not call YouTube, run an Actor, or classify any real comments. For official field and request semantics, see [YouTube comment fields](https://developers.google.com/youtube/data/reference/rest/v3/comments), [commentThreads.list](https://developers.google.com/youtube/data/reference/rest/v3/commentThreads/list), and [comments.list](https://developers.google.com/youtube/data/reference/rest/v3/comments/list).
