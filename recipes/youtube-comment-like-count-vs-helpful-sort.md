# YouTube Top comments are not a most-liked export

I maintain TubeText. This is a fictional comparison, not a live YouTube or Actor run.

[YouTube’s help](https://support.google.com/youtube/answer/13209064?hl=en-UM) says Top comments uses several signals beyond likes, including the comment, viewer and video. The [Data API](https://developers.google.com/youtube/data/reference/rest/v3/commentThreads/list?hl=en) documents time and relevance order for threads; it doesn't document a most-liked order or state that relevance reproduces the watch page.

Imagine you saved these two samples of top-level comments for one video:

| Comment | Top sample | Newest sample | Observed likes |
| --- | --- | --- | --- |
| A: asks how subtitles were made | First | Absent | 6 |
| B: likes the ending | Second | Second | 41 |
| C: asks for the source file | Absent | First | 0 |

For editorial triage, preserve the original order and selection method. A sort by likes puts B first **among these observed rows**, not across all comments. C can be important despite zero likes, and B appearing in two samples isn't two comments. Join by stable comment ID where available, keep source membership and timestamp, and separate replies from top-level comments. Missing from a sample is not automatically deleted or moderated.

[TubeText's comments Actor](https://apify.com/tubetext/youtube-tiktok-comments-api) documents raw export or optional analysis with a coverage note and like-related fields. A like-weighted summary and an unweighted count answer different questions, and neither represents everyone who watched. Label the actual scope and don't imply you can choose every native sort or retrieve all replies. See [raw rows versus a report](youtube-tiktok-comments-raw-vs-analysis.md).
