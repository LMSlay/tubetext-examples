# Verify which YouTube video owns a comment before analyzing it

A comment may look irrelevant to a video's subject. That is not evidence that the author intended it for another video, that a platform moved it, or that it is spam. A creator analyzing several uploads should keep **actual publication target**, **intended target (if independently documented)**, and **text topic** separate.

This is a static verification recipe using fictional IDs and data. No account history, live comment posting, deletion, API call or Actor run is involved.

## Keep the evidence in separate columns

For records you already have permission to use, record the source, observed time, and these values where available:

- Intended video ID: the target captured in a user's own contemporaneous record, for example the watch page when they wrote the comment. Otherwise unknown.
- Observed video ID: the video referenced by the YouTube comment thread, not the video mentioned in its text or simply the title of the page you expected.
- Comment ID: the exact top-level comment or reply ID from authorized platform evidence. For a reply keep its parent comment ID and verify the parent thread.
- Observation status: verified, conflicting, or unknown. Keep missing, private, removed, or unsampled content distinct from a confirmed mismatch.

YouTube's [comment history instructions](https://support.google.com/youtube/answer/6000976) explain how the author can inspect the original destination and get a highlighted comment link from the timestamp. Comments that disappeared from the history are not necessarily retrievable. Do not ask other users to share their account history or collect it.

For an existing authorized YouTube Data API export, check the [comment thread resource](https://developers.google.com/youtube/v3/docs/commentThreads): `snippet.videoId` refers to its video, `snippet.topLevelComment.id` identifies the top comment, and `snippet.totalReplyCount` is not necessarily the number of reply rows returned. A thread ID and a comment ID are separate fields. The [comment resource](https://developers.google.com/youtube/v3/docs/comments) also documents `snippet.parentId` for replies. A standalone comment may lack the video's ID; reconcile using the known parent thread instead of guessing. Community posts are a separate target type with restricted API availability; do not treat a post ID as a video ID.

## Static example

All names and IDs below are invented placeholders. The actual source IDs are assumed to come from authorized records, not inferred from the words of the comment.

| Case | Intended video | Verified published target | Other evidence | Result |
| --- | --- | --- | --- | --- |
| A | vid-A | vid-A | top comment id c-A | Match |
| B | vid-A | vid-B | top comment id c-B | Documented mismatch; cause unknown |
| C | unknown | vid-B | text mentions vid-A | Intent unknown; published on B |
| D | vid-A | unknown | comment not in bounded export | Unknown; no proof of deletion or mismatch |
| E | vid-A | vid-A | reply parent p-A verified under vid-A | Match |
| F | vid-A | unknown | reply parent p-X not resolved | Unknown; do not assign to A |
| G | vid-A | vid-A | same title as vid-B | Match by ID, never title |
| H | vid-A | post-P | confirmed community post | Different target type; exclude from video-only report |

For the fictional sample, there are six verified publication targets, of which five are videos and one is a community post. Of the five video observations, four have documented intent (A, B, E, G), with three matches and one mismatch. The observed mismatch fraction is 1/4 among those four, not 1/8 among all rows and certainly not a platform-wide frequency. C has no independent intent record. D and F lack destination proof. Do not mix H into video-only measurements.

## Where TubeText fits

[TubeText YouTube & TikTok Comments Scraper](https://apify.com/tubetext/youtube-tiktok-comments-api) accepts specified public video links. Its documented raw comment rows provide text and interaction fields; results can also carry bounded-sample coverage information. It can help summarize topics for the actual sampled videos when inputs and result provenance are recorded. The public documentation does not establish a complete independent comment-ID/parent-thread verification interface. Keep the original platform evidence for the ID check, or mark that check unknown. Its `authorKey` is salted for one run and is not a cross-run identity. Do not use it to infer intent or link people across videos.

Keep comments with no verified source ID separate from verified attribution. A source's actual topic analysis may still be useful without a claim about what the commenter meant. This workflow does not repair the YouTube client or move comments, and the tool cannot establish the cause of a platform mismatch. To correct your own comment, use YouTube's documented edit/delete controls; no automated reposting is required or demonstrated here.

For a creator's comparison report, preserve the original video link or exact ID, sampling window, limits and coverage note before comparing themes. Do not mix a single requested sample with a complete platform export. Check the Actor's current terms and pricing before any real run.
