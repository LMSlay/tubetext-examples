# Count video questions without treating reply samples as complete

For a creator choosing the next tutorial, ten separate top-level questions are a different signal from one question with ten replies. Replies add depth and objections; they need not represent ten independent requests.

1. **Write down the sample.** Record video ID, collection time, sort and any cap. Keep a top-level comment ID and each available reply's parent reference in separate fields when the source supplies them. If parent identity isn't available, don't reconstruct it from order.
2. **Report two counts.** For each theme, report distinct observed top-level threads and sampled replies separately. A theme in a reply can enrich the idea without increasing the independent-thread count. A commenter may appear more than once; don't call either count unique viewers without evidence.
3. **Track reply coverage per thread.** [YouTube's comment-thread API](https://developers.google.com/youtube/data/reference/rest/v3/commentThreads) can include a subset of replies. A reported reply count is not a count of rows you have. If you're using the authorized API, the separate comments listing can retrieve additional reply pages for the parent. A capped collection or failed continuation is partial; a disabled comment surface isn't proof of zero audience interest.
4. **Use the brief to record a hypothesis.** Pick a question recurring across threads; use exact reply examples to explain edge cases. [TubeText's public comments Actor](https://apify.com/tubetext/youtube-tiktok-comments-api) documents comment exports for supplied video links. Inspect your actual output before assuming parent or complete reply coverage. No reply graph or hidden-comment access is promised here.

| Static input | Report |
| --- | --- |
| One parent and ten replies mention the same tutorial | One observed thread; ten observed replies |
| Three independent parents mention the same topic | Three observed threads |
| Metadata reports eight replies; only two rows returned | Two observed of eight reported; incomplete |
| Main threads load, reply continuation fails | Thread sample usable; replies partial or unknown |
| Comments unavailable or disabled | Access/status issue, not zero requests |

[Charli Marie's creator FAQ](https://charlimarie.com/blog/youtube-faq) describes listening to questions in comments and emails before choosing videos. This checklist uses synthetic inputs; no Actor run or audience outcome was measured.
