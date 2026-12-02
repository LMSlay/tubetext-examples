# YouTube live chat replay vs. comments on the video

A livestream archive can show two different conversations. **Live chat replay** is the chat that accompanied the broadcast. **Video comments** are the threads attached to the watch page. If you need audience questions from the live demo, a video-comment export is not a substitute.

## A fictional workshop

At playback time 08:14, a viewer asks “Can I export SRT?” in the live chat. After the stream, another viewer posts “Where’s the CSV template?” as a video comment. The creator also pins a link in a video comment.

- A post-stream comment export can contain the CSV question and the pinned link. It does not establish whether anyone asked about SRT in the broadcast chat.
- If chat replay is available, look for the SRT question there. If replay is off or unavailable, mark chat coverage as **unavailable**, not “no questions.”
- Keep source type separate in your notes. A replay offset and the publication time of a video comment are not interchangeable.

## Choose the endpoint or workflow before exporting

[YouTube Help](https://support.google.com/youtube/answer/9826490?hl=en) describes chat replay on stream archives and how a creator can turn it off. [YouTube’s live chat listing API](https://developers.google.com/youtube/v3/live/docs/liveChatMessages/list) expects a live chat ID and documents a `liveChatEnded` error; don’t design it as a post-event replay export. If you need reliable coverage for your own authorized future event, plan chat capture during the event and validate any gaps. For watch-page threads, use the separate [comment thread API](https://developers.google.com/youtube/v3/docs/commentThreads/list) with the video ID.

For authorized public watch-page comments, see the [TubeText raw comments vs. analysis guide](youtube-tiktok-comments-raw-vs-analysis.md). It is a comments workflow, not a claim that the tool exports live chat replay. No export or live capture was run for this example.
