# Separate TikTok video metrics from expiring asset links

A video row in a creative research spreadsheet can be useful even after an attached cover link has expired. Replacing a temporary asset URL should not create a new video record, reset its historical metrics, or make a missing view count equal zero.

[TikTok's video-object documentation](https://developers.tiktok.com/docs/en/tiktok-api-v2-video-object/) distinguishes a string video ID, posting time, share URL, cover image link and individual interaction counts. It specifies a six-hour lifetime for the cover image URL in that API. That lifetime applies to that documented cover link, not to every video-file URL or to the public post itself. The [authorized video-query endpoint](https://developers.tiktok.com/docs/en/tiktok-api-v2-video-query) can refresh covers of videos belonging to the authorized user. It is not a general mechanism to retrieve private or unrelated videos.

A [past public support request](https://apify.com/lexis-solutions/tiktok-trending-videos-scraper/issues/is-there-a-way-to-ge-l82ybSswlfvQEe8JH) for per-video engagement and an asset link illustrates why creators and researchers need both records. Its present resolution and the reported runs are not established here.

## Keep three independent records

1. **Video identity:** original platform, exact post ID as text where independently verified, public share link, posting date where supplied. See [ID handling in spreadsheets](keep-tiktok-video-ids-as-text.md). A changed temporary URL is not a new post.
2. **Metric observation:** source and observation time, views, likes, comments and shares as returned. Missing or inaccessible values remain unknown. Save counts only when the authorized source exposes them; do not silently set an unavailable count to zero. Keep historical observations rather than overwriting them with the newest value.
3. **Asset and analysis evidence:** reference to the specific video or authorized file, asset type, observed availability, expiry information when known, and validation time. A cover image is not playback evidence. Mark a failed or expired retrieval separately and retain any previous valid observation. Distinguish an independently verified deleted or private post from a mere failure to retrieve an asset. Do not bypass access limits or retain media you lack permission to retain.

At each observation, compute `(likes + comments + shares) / views` only if those four fields are known, comparable and views are positive. Saves are an additional metric, not a hidden addition to that definition. A count measures interactions, not necessarily unique people, and the ratio does not establish retention, purchases or profit.

## Fictional observations, same metric definition

| Video / time | Views | Likes / comments / shares | Asset status | Result |
| --- | ---: | --- | --- | --- |
| A / Mon 09:00 | 1,000 | 60 / 10 / 5 | Cover link C1 valid | 7.5% observed |
| A / Mon 16:00 | 1,500 | 85 / 12 / 8 | C1 expired; post availability not established | 7.0% observed |
| A / Mon 16:15 | Not returned | Not returned | New authorized cover C2 valid | Asset refresh only, no new metric observation |
| B / Mon 16:00 | 600 | 40 / unknown / 3 | Cover not returned | Engagement ratio unknown |
| C / Mon 16:00 | 0 | 0 / 0 / 0 | Asset not checked | Ratio undefined |
| D / Mon 16:00 | Unknown | Unknown | Access failure | No new count or playback evidence |

There are four video identities, five attempted metric checks, two comparable metric observations for A, and one asset-only refresh. A's two valid observations differ by 500 views, not 2,500 new views; counts may also be corrected downwards. Do not compare observations with different elapsed periods, source definitions or scopes as if they measured equal performance.

## Connect the observation to a creative breakdown

[TubeText Video Breakdown AI](https://apify.com/tubetext/video-breakdown-ai/output-schema) documents optional `url`, `platform`, `status`, `hook`, `shots`, `engagementRate` and other content fields. Its stated engagement formula matches the one above. The schema does not guarantee every individual count, a permanent media URL, or a stable item-ID field; use authorized source metadata when necessary. Account-summary rows are separate from individual video rows. Match creative analysis to the verified video and capture time, and check the actual visual/audio material before drawing conclusions. If a new analysis fails, do not substitute an unrelated video or discard prior evidence.

Use the [current pricing](https://apify.com/tubetext/video-breakdown-ai/pricing) before running. An asset refresh is not automatically a free analysis retry; determine event charges from the actual run. This is a static reconciliation method and fictional dataset, not a live product test, media download, paid-ad attribution report, or claim that expired links can always be recovered.
