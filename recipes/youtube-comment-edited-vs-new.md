# Check whether a YouTube comment is edited or genuinely new

When exporting public YouTube comments weekly, count a new comment by its stable comment ID, not by a changed text string or a later edit date. Otherwise an edited question can inflate your new-comment count or leave a quote in your report that the viewer has already corrected.

[YouTube's comment resource documentation](https://developers.google.com/youtube/data/reference/rest/v3/comments) distinguishes a comment's ID, original publication time (`publishedAt`) and most recent edit time (`updatedAt`). A reply also has a parent ID. Use comment IDs from individual rows, not the enclosing thread ID.

## Worked example: two fictional export snapshots

| Comment ID | Nov 23 snapshot | Nov 30 snapshot | Count it as |
| --- | --- | --- | --- |
| c1 | “Where is the export?” | “Found the export. Where is the SRT option?” | One edit to a known comment; zero new comments |
| c2 | Not observed | “Does it work in Spanish?” | Newly observed; count as newly published this week only if its publication time is in the window |
| c3 | “Thanks!” | Not observed | Missing from this snapshot; do not assume it was deleted |

Keep the collection timestamp and original publication timestamp separately, and compare the same text format in both snapshots. If your export does not provide a reliable ID or edit timestamp, say what was observed and leave the edit date unknown. If the batch only includes top comments or selected replies, the sample cannot establish how many total viewers asked a question. Before quoting an edit, reopen the source and verify the current wording.

See [raw comment rows versus an audience report](youtube-tiktok-comments-raw-vs-analysis.md) and [the difference between reported and exported replies](youtube-thread-reported-vs-exported-replies.md) for the capture step. This is a synthetic comparison, not a live API or Actor run.
