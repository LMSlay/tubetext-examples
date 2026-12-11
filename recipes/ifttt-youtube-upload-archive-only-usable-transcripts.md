# Archive usable YouTube transcripts from IFTTT, not just finished runs

Use this pattern if you want to save transcripts of your own new public YouTube uploads. IFTTT and Apify provide the pieces, but this is a static walkthrough, not a published or run-tested Applet.

1. In the launch Applet, use IFTTT's [new YouTube upload trigger](https://ifttt.ai/youtube/triggers/new_video_uploaded_yt). Connect the intended channel and select the trigger's video `Url` ingredient. In [Apify Run actor](https://ifttt.ai/apify/actions/run_actor), select the [YouTube Transcript Actor](https://apify.com/tubetext/youtube-transcript-fast). For its input, use the `urls` array and insert the actual URL ingredient as its single string element, not the word “Url.” Use the Actor's [input reference](https://apify.com/tubetext/youtube-transcript-fast/input-schema) for additional fields. Apify's [IFTTT guide](https://docs.apify.com/integrations/ifttt) notes that the chooser draws from the 50 most recently used items; a missing Actor can require a preparatory run. Check price and run budget before doing one.
2. In the delivery Applet, watch that Actor with [Actor run finished](https://ifttt.ai/apify/triggers/actor_run_finished). Treat `RunStatus` other than `SUCCEEDED` as a failure to deliver, even if a partial dataset exists. Use the trigger's `DefaultDatasetId` to [read the dataset](https://ifttt.ai/apify/queries/get_dataset_items); never substitute “latest run.” The query returns `JsonData` as a string. If your destination cannot validate that payload, use a private staging destination and validate there before promoting anything to the transcript archive.
3. Check that a row has the expected `videoId` and nonblank `transcript`. The finish trigger is scoped to the Actor, not specifically to the launch Applet. Compare the video with the public uploads you intended to archive; without that comparison, a manual run of another video could be delivered too. Use video ID and the intended language (when archiving multiple languages) as the destination's duplicate key; if your destination can only append, don't promise automatic deduplication.

| Fictional result | Archive? |
| --- | --- |
| `FAILED`, dataset includes partial text | No |
| `SUCCEEDED`, `no_transcript` and no text | No |
| `SUCCEEDED`, text for a different video | No |
| `SUCCEEDED`, correct video, nonblank text, previously archived in that language | No duplicate; keep existing |
| `SUCCEEDED`, correct video, nonblank text, new archive key | Yes |

Check both [IFTTT plans](https://ifttt.ai/plans) and [Apify Actor pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing). Polling can delay delivery, and availability of the query or filtering features depends on your IFTTT plan. Apify charges are separate. An empty result is not a promise that the complete workflow was free. No accounts were connected, Applets published, or Actor runs started for this guide.
