# Check the denominator before reporting Instagram Reels watch time

A public view count can't tell you how many people watched or how long they watched. [Instagram's Reels Insights documentation](https://srt.facebook.com/help/instagram/202865988324236) distinguishes starts and replays from estimated unique viewers. It describes average watch time as total watch time divided by initial views, not all views including replays.

### One synthetic Reel

| Owner metric | Example |
| --- | ---: |
| Initial views | 1,000 |
| Replays | 500 |
| Views including replays | 1,500 |
| Total watch time including replays | 9,000 seconds |
| Estimated unique viewers | 800 |

The documented average is **9 seconds**, not 6 seconds. There aren't necessarily 500 distinct rewatchers. Someone counted as a viewer may have seen the Reel without playing it.

1. Record the Reel ID, platform and original metric label, plus where and when it was shown. [Instagram describes a separate profile display](https://srt.facebook.com/help/instagram/323823612324730/); don't assume a profile count has the same definition as an Insights counter or generalize across platforms.
2. Compare at the same age or reporting window. Keep public observations separate from metrics in your authorized creator dashboard. Don't infer replay share, unique reach, watch time or why one Reel spread farther from public views.
3. If initial views are unavailable, report the average as shown in the authorized dashboard or leave the calculation unavailable. For a cross-post, verify whether the particular field includes another platform before pooling or attributing it. Don't add estimated unique counts across posts to estimate distinct people.

[TubeText Instagram Reels Transcript](https://apify.com/tubetext/instagram-reels-transcript) is a transcript workflow, not access to a competitor's private Insights. This is a static calculation, not a live Actor run or a diagnosis of any account.
