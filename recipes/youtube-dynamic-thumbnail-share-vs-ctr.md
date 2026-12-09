# Why a YouTube Dynamic Thumbnail shows on Home but not in Search

YouTube documents two places where Dynamic Thumbnails can vary by viewer: Home and Watch Next. Search, channel pages, playlists, TV apps and external embeds use the designated default. Localized-audio or translated-title viewers also see Thumbnail 1 instead of the primary-language experiment. Start with the surface and language before treating a different image as an upload bug.

| Where you checked | What to compare |
| --- | --- |
| Home or Watch Next, primary language | In Studio, look at the experiment's recent impression share and watch-time results separately. |
| Search, playlist, channel page, TV app or external embed | Check the default thumbnail; a second image on Home is not a mismatch by itself. |
| Viewer using a localized version | Check Thumbnail 1 and verify which audio or title language is active. |

## Example: 70% is not click-through rate

Suppose Studio shows image A served 70% of recent Dynamic impressions and B served 30%. These shares describe which image was shown, not how often people clicked. They do not establish which image would perform better in Search or whether there was any watch-time improvement. If you stop the experiment, YouTube says the option with the highest recent impression share becomes the default. Check that image, and its paired title if you used one, before ending the experiment.

**Creative check:** If A claims a setup takes “one step,” find the moment in the video that proves it. [TubeText Video Breakdown](https://apify.com/tubetext/video-breakdown-ai) can give a starting shot list for supported public videos you have permission to analyze. Check the actual frames yourself. A shot list doesn't expose Studio experiment data or predict watch-time gain.

This is a fictional example, not a live experiment or Actor run. See [YouTube's Dynamic Thumbnails documentation](https://support.google.com/youtube/answer/18997321) and its separate [standard A/B testing guide](https://support.google.com/youtube/answer/16391400).
