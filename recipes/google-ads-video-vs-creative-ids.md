# Google Ads Transparency: a new creative ID is not always a new video

If you collect YouTube ads each week, decide whether your report counts **new playable videos** or **new creative records**. One video can be reused under more than one creative ID.

| Question | Keep track of |
| --- | --- |
| Have we analyzed this source video already? | The YouTube video ID, where present. Keep Google-hosted video rows separate; they may have an HLS stream instead of a YouTube ID. |
| Is there a newly observed ad record for this advertiser? | The advertiser and creative ID together. Keep the selected region and date window with the observation. |

**Static example:** Snapshot A has one row for video `V1` with creative `CR-A`. A comparable snapshot B has one row for `V1` with `CR-A` and `CR-B`. That is zero new YouTube videos and one newly observed creative ID. It is not proof the creative was first served on the snapshot date, and no second analysis of the same source video is necessary just to report the new ID. Check the ad page separately if the creative record itself matters.

[TubeText's Google Ads Transparency video Actor](https://apify.com/tubetext/google-ads-transparency-video) groups creative IDs on the source video row. Its documented `onlyNew` option skips videos already delivered to the same account for that advertiser and region. Use it for a queue of **new videos**. Do not interpret an empty delta as “no new creative IDs.” For creative-level monitoring, compare comparable saved snapshots that include existing videos, or use a creative-level source if your report also needs non-video or unresolved records. If you obtain a fresh snapshot, returned rows may be charged again. First compare saved exports if you already have them.

The Actor documents worldwide first/last shown fields and regional query filters; don't infer local first/last shown from those worldwide dates. A shorter date window, row cap or incomplete video resolution can also change what you observe. Video views are not ad impressions, spend or conversions.

On the Apify Free plan, [current list prices](https://apify.com/tubetext/google-ads-transparency-video/pricing) imply $0.06005 for 20 delivered videos with captions off and one applicable start before credits. That is a conditional estimate, not a receipt. The example uses invented IDs; no Actor ran.

Source: [Google Ads Transparency Center scope and filters](https://support.google.com/adspolicy/answer/13733850?hl=en).
