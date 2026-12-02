# Why a 60-second filter misses YouTube Shorts

If you build a Shorts inventory from a channel's uploads, do not use a duration cutoff as the source of the Shorts label. For ordinary channels, [YouTube Help](https://support.google.com/youtube/answer/15424877) says square or vertical videos uploaded on or after October 15, 2024 can be classified as Shorts up to three minutes. Official Artist Channels and channels linked to a music Content Owner have a separate December 8, 2025 transition for uploads over a minute.

| Fictional upload | Why duration alone fails |
| --- | --- |
| 01:28 vertical, uploaded in January 2026 on a standard channel | A 60-second cutoff drops it even though it fits YouTube's published Shorts rule. |
| 00:45 horizontal, same month and channel type | A 180-second cutoff includes it, but it does not meet the shape rule. |
| 01:28 vertical, uploaded in September 2024, standard channel | Same length and shape as the first row, before the three-minute eligibility change. |

1. For a channel inventory, start with entries shown on its **Shorts** tab. Keep the video ID, observation date, observed source and raw duration as separate fields. Keep entries from a mixed uploads list as **unclassified** until you have a Shorts observation; a missing tab observation does not prove a video is long-form.
2. Use [YouTube Data API `contentDetails.duration`](https://developers.google.com/youtube/v3/docs/videos#contentDetails.duration) for length when that is your data source: parse ISO 8601 (`PT1M28S` is 88 seconds). YouTube notes that encoding can make this differ slightly from playback duration. Check borderline entries on YouTube instead of treating a one-second difference as format evidence.
3. Count inventory and playable/transcribable entries separately. YouTube says Shorts over one minute with an active Content ID claim are blocked. Preserve the observed status rather than assuming there was never a Short.

[TubeText YouTube Shorts Scraper](https://apify.com/tubetext/youtube-shorts-scraper) documents channel handles and Shorts links as inputs, with `shortId`, `publishedAt`, `durationSeconds` and an optional transcript as outputs. For an inventory, leave transcripts off unless you need spoken text, and check [event pricing](https://apify.com/tubetext/youtube-shorts-scraper/pricing) before running. TubeText Labs maintains the Actor. The rows above are synthetic; no Actor or channel crawl was run, and this example does not establish export completeness.
