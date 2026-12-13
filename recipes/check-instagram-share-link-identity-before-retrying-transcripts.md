# Check Instagram share-link identity before retrying a transcript

A share link and a Reel permalink can point to the same post. A share token is not necessarily the post's ID. Counting copied links can therefore overcount actual work, while guessing that two similar posts are identical can cause you to miss one.

1. **Confirm the post first.** Use an owner-verified permalink or verify the resulting post through an authorized view. A login prompt or generic page isn't the media, even if the request reports success. If the post can't be verified, ask for an accessible canonical permalink or mark the input unresolved.
2. **Check the existing result.** Within the same authorized project, compare the verified post, output options and any relevant source revision. If a still-valid transcript meets the request, reuse it. Different length limits or missing requested on-screen text may make the prior result unsuitable.
3. **Reconcile the previous attempt before retrying.** A pending run or unclear receipt isn't a confirmed failure. Check the existing run and result before submitting again. Check actual billing separately; neither the number of copied links nor the number of dataset rows tells you what was charged.

| Fictional input | Verified result | Decision |
| --- | --- | --- |
| Share link A | Same post and requested outputs as a complete approved transcript | Reuse |
| Share link B | Opens a login prompt | Leave unresolved; don't guess from the token |
| Reel permalink C | Different post with a similar thumbnail | Treat as a different source |
| Same post, now with on-screen text requested | Prior transcript has speech only | Decide whether new processing is necessary |

[Yeogidam issue #782](https://github.com/woowacourse-teams/2026-Yeogidam/issues/782) describes one app treating an Instagram share token as a post ID and processing the same post again. It is a workflow example, not a TubeText incident or a test of Instagram access.

[TubeText Reels input](https://apify.com/tubetext/instagram-reels-transcript/input-schema) documents generic Instagram share links. Its [output schema](https://apify.com/tubetext/instagram-reels-transcript/output-schema) lists separate input, shortcode, URL and status fields; check the actual result rather than relying on the copied string. The optional cache defaults off. Under its documented conditions, a hit avoids result-event charges, but run or platform costs may apply. This checklist uses fictional inputs; it doesn't verify every share-link variant or promise billing deduplication.
