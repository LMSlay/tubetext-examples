# Why a YouTube comment in Held isn't in your public export

Use [YouTube Studio's Held tab](https://support.google.com/youtubecreatorstudio/answer/9482367) to check comments on a channel you manage. A public export answers a different question: what is visible to viewers at the time and within the sample? It should not be used to count items awaiting moderation.

## Check the filter and the type of row

This is a synthetic example, not a comment export:

| What happened | What a public list might show | What the owner should verify |
| --- | --- | --- |
| Top-level A is published; reply R is held | A, possibly without R | A's thread can also appear in a held-thread query because a reply is held. The entire thread isn't therefore private. |
| Top-level B itself is held | No B | Check B in Studio's Held tab. |
| Published C is absent from an export capped at ten items | No C | Confirm sample limit, sort and capture time before assuming moderation. |

The [official commentThreads.list reference](https://developers.google.com/youtube/data/reference/rest/v3/commentThreads/list) says published is the default. For a channel you are authorized to manage, `moderationStatus=heldForReview` requires an authorized request. Don't combine that filter with `order=relevance` or a specific thread `id` and interpret the response as the moderation queue: those options make the method ignore the moderation filter. The deprecated `likelySpam` value returns an empty list, not proof of no spam. Use Studio to inspect individual comments and distinguish the parent from a held reply.

If you are analyzing **public** reactions, [TubeText's public comments Actor](https://apify.com/tubetext/youtube-tiktok-comments-api/input-schema) documents a raw comments mode. Compare public samples using the same video, cap and observation time, and keep moderation data separate. Do not assume any public exporter can see private moderation state or exhaust public replies. This TubeText-maintained example was checked against the public documentation; no live Actor run or moderation action was performed.
