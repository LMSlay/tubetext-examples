# Why Vimeo review comments stay with the old version after a restore

If you restore V1 and the new current version shows no comments, start with **Version History**, not a new transcript. Vimeo can make V1's footage current under a new version number. It keeps earlier feedback in the history rather than moving it onto the restored version. Open the version on which the reviewer actually left the comment. [Vimeo: Manage versions and access history](https://help.vimeo.com/hc/en-us/articles/12426058338961-How-to-manage-video-versions-and-access-history).

## Example: three different meanings of 00:12

These are made-up clips and notes, not an export from Vimeo or an Actor run.

| Asset and version | At 00:12 | What to carry over |
| --- | --- | --- |
| Public reference, clip A | Product first appears | A reference observation, not a client instruction |
| Private review, V2 | Price card appears; reviewer says the price needs fixing | The note stays with V2 |
| Private review, V3 restored from V1 | Product close-up; price card is at 00:18 | Flag the V2 note for review at 00:18 only after comparing the actual shots |

For a handoff, keep the asset identifier, version, timestamp, the note and its source together. If the corresponding shot is unclear, mark it **unmapped**. Finding the same shot does not copy a comment, change its status or transfer sign-off to another version.

## Which tool should I use?

- **Recover a review note:** use Vimeo's version history and verify the account can see collaborator comments. A [review link](https://help.vimeo.com/hc/en-us/articles/12426192100113-How-to-use-and-manage-video-review-links/) can provide access to an otherwise nonpublic clip. Don't pass it to a third-party tool as a public reference.
- **Analyze an authorized public reference before editing:** [TubeText Video Breakdown](https://apify.com/tubetext/video-breakdown-ai) provides hooks, shot lists and pacing for supported public YouTube, TikTok and Instagram sources. Keep its timestamps on the public reference's clock. It doesn't recover Vimeo review notes or approvals, and this example does not require a paid run.
