# Triage public TikTok questions without treating the export as your inbox

If a small team wants to catch questions under its own videos, use a public comment sample as a review list, not as a complete support queue. TikTok's [comment controls](https://support.tiktok.com/en/account-and-privacy/account-privacy-settings/manage-comments) can hide some comments pending review. [Direct messages](https://support.tiktok.com/en/using-tiktok/messaging-and-notifications/direct-message) are a separate surface. Have someone with the account's permission review those directly in TikTok.

[TubeText's YouTube & TikTok Comments API](https://apify.com/tubetext/youtube-tiktok-comments-api) in raw-comment mode can provide a public sample for authorized videos. The TikTok sample is top-ranked, not a guaranteed chronological sweep, and replies are not sampled. Don't infer a complete queue, DM contents, or responses from the export. See [raw rows vs. the audience report](youtube-tiktok-comments-raw-vs-analysis.md) for the output choice.

## Fictional daily sweep

| What the reviewer finds | What to record |
| --- | --- |
| Public comment asking “Is there a weekend viewing?” appears on two consecutive exports | If the source video and stable comment ID match, keep one case. Record the original observation separately from the second export. |
| That comment disappears from the next top-ranked sample | Keep its status unchanged until someone checks the original post. A sample can change without the comment being deleted, answered, or moved. |
| A new request appears only in the authorized TikTok inbox | Review it there. Don't paste private messages or personal contact information into the public export or an external analysis tool. |
| A teammate records a response or an actual booking in the team's own system | Count only the verified action: an answer, a referral, and a completed booking are different events. |

Use separate counts for unique sampled questions, questions reviewed, and responses verified by the team. Record response time only when you know the question and response timestamps; time since your first export is a different metric. If you need reliable 24-hour coverage, the ranked sample by itself cannot verify it.

Synthetic example only. No live account, private inbox, or Actor run was used.
