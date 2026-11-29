# Report comment mentions separately from replay peaks

If someone asks which moment drew the most comments, first check what the sample can actually answer. A YouTube most-replayed peak is a viewing signal. An explicit timestamp in a comment is a separate piece of evidence. A model's thematic grouping is different from both.

## A fictional report

Suppose you review 200 top-ranked comments from one long video. In that sample, 12 distinct comments explicitly mention `1:14`. Separately, the most-replayed chart peaks at `2:42`. Replies were read only on selected threads.

> Of the 200 top-ranked comments we read, 12 explicitly referenced 1:14. Replies were sampled on selected threads. The replay chart separately peaked at 2:42; that does not tell us how many comments referred to it.

Use the same video ID, time window, counting unit, and scope throughout the report. Count one comment once per reported time window, even if it repeats the timestamp. Exclude links or timestamps that refer to another video. If you only have a theme such as “people asked about the setup,” report the theme without assigning it a second.

## What to carry over from an export

- Keep `commentsFetched` and `coverageNote` alongside the answer. Note sorting, any partial fetch, and whether replies were sampled.
- Use `signalSources` and comment `alignment` to distinguish replay data from explicit timestamp references and text-based matches. A relevance link to a moment does not automatically make a comment an explicit reference.
- If `momentMethod` reports semantic beats, treat those beats as topics rather than a count of reactions by second. The Actor reports that TikTok replies are not sampled.
- Keep commenter counts within each run. Two exports with 30 and 40 distinct sampled authors can have anywhere from 0 to 30 overlapping authors. `authorKey` is salted per run, so the results do not establish returning commenters or 10 new people. Don't publish raw comments just because names are omitted.

See the [TubeText Comments Actor documentation and pricing](https://apify.com/tubetext/youtube-tiktok-comments-api) for available rows and fields, and [matching comment timecodes to caption cues](youtube-comment-timecodes-to-caption-cues.md) if you need to review a cut. These figures are fictional; no comments were collected or Actor run.
