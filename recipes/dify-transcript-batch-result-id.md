# Match Dify batch transcripts to the right video after one item fails

If you send several public video URLs through a Dify Iteration node, don't assume the nth returned transcript belongs to the nth input in every error mode. [Dify's error-handling docs](https://docs.dify.ai/en/cloud/use-dify/build/predefined-error-handling-logic) distinguish stopping the batch, leaving nulls with `continue-on-error`, and dropping failed outputs with `remove-abnormal-output`.

**Static example:** Inputs are videos A, B, C. B fails. With failed outputs removed, the result includes A and C. Pairing those two output positions with the original input positions would silently save C's transcript as B's.

1. Carry a stable source key on every successful item, for example the platform plus its video ID. If the same video was intentionally requested twice, give each request its own request key as well.
2. Keep a separate list of expected keys. Compare returned keys against it and mark missing ones as unverified or failed only when supported by node logs. Record an explicit no-transcript response separately from a failed API call.
3. Retry only the failed or unverified keys, after verifying the input and failure cause. Write the result to the same key so a retry updates the right row instead of appending an unrelated transcript.

Test with the A/B/C example before indexing transcripts into a knowledge base. You should see a gap at B, C still linked to C, and no duplicate C after a retry. [TubeText's Dify integration](https://marketplace.dify.ai/plugin/tubetext/tubetext) and [YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast) are possible inputs; check the actual fields in your version. This guide is a synthetic walkthrough, not a tested workflow or live Actor run.
