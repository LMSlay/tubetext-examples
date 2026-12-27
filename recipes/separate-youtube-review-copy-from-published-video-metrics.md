# Keep YouTube feedback-copy views separate from published-video metrics

If you're asking for editing feedback before publishing, the draft critique and the public release answer different questions. Don't combine their viewing statistics and don't assume a few external visits determine whether YouTube recommends the released video.

## Keep identity and access explicit

Record the review file's revision, the final publication revision, the video ID for each upload, access rules, and when the review occurred. A separately uploaded copy has a different video ID. Changing the visibility of the **same** upload does not create a separate ID; do not treat its earlier viewing history as a different video.

For confidential material, use an approved access-controlled review method. YouTube explains that [unlisted links can be viewed and reshared by people who obtain them](https://support.google.com/youtube/answer/157177?hl=en); unlisted is not confidential or access-controlled. Avoid uploading a review copy if your permissions do not cover it. Obtain real editorial feedback, not coordinated or purchased viewing.

## Example: two copies, two purposes

This fictional example uses one observation window and a consistent set of nonoverlapping, eligible views and their matched watch time. The review copy R is an older edit; P is the separately uploaded public revision. Numbers are illustrative and not actual analytics.

| ID and revision | Traffic source | Views | Matched watch time | Average duration |
| --- | --- | ---: | ---: | ---: |
| R, review v1 | External | 12 | 240 sec | 20 sec |
| P, release v2 | External | 10 | 200 sec | 20 sec |
| P, release v2 | Browse | 100 | 6,000 sec | 60 sec |

For P, the combined duration across these two covered sources is 6,200 / 110 = **56.4 seconds**. Including R would produce 6,440 / 122 = 52.8 seconds, but that describes a mixture of two different uploads and revisions. It isn't P's viewing duration. The mean of the two source averages (40 seconds) is also not P's weighted result.

Low external retention for P is an observation, not proof that external viewers caused lower browse distribution. The external sample is only ten views, and source audiences may have different intent. Browse impressions and their attributed views are separate metrics from all views. Use the same release age, format, date range and source definitions for comparisons. If any matching watch-time or view field is unavailable, mark that rate unknown rather than invent it. YouTube Studio's [Reach reports](https://support.google.com/youtube/answer/9314355?hl=en) distinguish external and internal traffic sources.

## Review what you can actually change

- Ask reviewers to label feedback with the version and a playback timestamp. Check whether the opening's promise is fulfilled, whether an example is clear, or whether a pause is too long.
- Reopen the released revision before applying a draft timestamp; if you changed the intro, the old timestamp might point somewhere else.
- Keep the published video's owner-authorized analytics separate. Don't ask people to generate artificial views. Compare repeated releases at consistent ages and treat small samples as inconclusive.
- If your source is an accessible video you have permission to process, [TubeText Video Breakdown AI](https://apify.com/tubetext/video-breakdown-ai/output-schema) can help organize visible content structure and pacing. It doesn't read the private traffic-source metrics, establish algorithmic effects, or guarantee access to unlisted videos.

This is a static comparison worksheet, not a live Actor, channel experiment, or claim about the recommendation system.
