# Verify speech evidence before accepting a media-reader result

A reader can return a valid JSON object, a video title, and thousands of characters without reading a single word spoken in the video. Treat process success and evidence coverage as separate checks.

## Check each result against the question

1. **Check the item.** Record the requested and observed media IDs or canonical URLs. A redirect to a channel, homepage, or different episode doesn't satisfy the request.
2. **Check the stage.** A response accepting a job isn't the finished result. Wait for a terminal status and an output artifact before making a content claim. Record failed, blocked, unknown, partial, and complete separately; don't retry around an access restriction.
3. **Check what the output actually contains.** Title, description, page navigation, and show notes can support claims about those fields, not a spoken quote. Use a transcript or actual audio to verify speech. Use the relevant frames to verify what was shown; a speech transcript can't do that.
4. **Check coverage.** Carry forward the source timebase, observed intervals and gaps. A verified 12-second clip can support a quote inside that clip but can't support a claim about the entire episode. Missing captions or empty text don't establish silence; document silence only where audio was actually checked.

| Fictional result | What you can use it for |
| --- | --- |
| Exit 0, correct video ID, 28,000 characters of page text, no transcript | Page metadata only; speech not verified |
| Correct video, verified transcript from 0:00–0:12 of 1:00 | Speech in that interval only; visuals not verified |
| HTTP 202, then terminal extraction failure | No content claim from the failed job |
| Access denied for the requested source | Blocked; use an authorized copy only if available |

Use already-authorized captions first. If you have permission and no usable timed transcript, [TubeText Any Video's output schema](https://apify.com/tubetext/any-video-podcast-transcript/output-schema) describes transcript outputs suitable for a draft. Verify important quotes against the source. The transcript isn't a check of frames or a fix for a third-party reader.

[x-reader's public report #63](https://github.com/runesleo/x-reader/issues/63) describes one version where a successful command returned page text and no spoken content. The [tested version's classifier](https://github.com/runesleo/x-reader/blob/8b2104e/x_reader/evidence.py#L1231-L1278) distinguishes that partial result from a transcript. This guide is a downstream acceptance check, not a reproduction or a claim about later releases.
