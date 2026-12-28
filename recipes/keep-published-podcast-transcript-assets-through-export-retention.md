# Keep published podcast transcript files available when temporary exports expire

A successful transcript export is not yet a published transcript. If your podcast feed points to a short-lived processing result, a listener can lose access even though the episode still plays.

## Separate three lifecycles

- **Processing:** save the episode identifier, exact audio edition, requested language and completed export status. [Apify storage documentation](https://docs.apify.com/storage) distinguishes unnamed storage (retention depends on the plan) from named storage retained until deleted. Neither an Actor run ID nor a time-limited sharing link is a permanent public file contract.
- **Publication:** save validated transcript bytes at a URL you control and intend to keep available for that episode and language. The [Podcasting 2.0 schema](https://github.com/Podcastindex-org/podcast-namespace/blob/main/podcast.xsd) defines a transcript tag with a URL and media type, with an optional language. For generated WebVTT, check the actual file, not just an extension or a JSON string that contains the VTT.
- **Retention:** decide when episodes and their associated audio, transcript and chapter files leave your own publishing catalog. Also account for cached feeds and older links. Removing a file while an active item still references it leaves a broken link. Naming an Apify storage can preserve processing data, but is not a substitute for maintaining a publication endpoint.

## Example handoff gates

| Fictional episode state | Publish a new transcript link? | Next action |
| --- | --- | --- |
| A: generated VTT, still in temporary storage | No | Save and validate the correct asset at the intended host. |
| B: VTT at stable host; anonymous read returns expected bytes and format | Yes, if edition, language and ownership were verified | Add the transcript reference to B's item; check feed and player. |
| C: audio replaced, previous transcript still available | Not until the new edition is checked | Do not silently reuse old timings. Keep the last verified association or hold it from publication as appropriate. |
| D: item still present; housekeeping proposes deleting its VTT | No deletion yet | Check every active reference and your retention policy. |
| E: item retired and all retained references checked | Not a new publication | Archive or remove only as allowed by your policy, considering cache and recovery needs. |

For B, a possible fictional feed reference after publication is:

```xml
<podcast:transcript
  url="https://podcast.example/episodes/b.en.vtt"
  type="text/vtt"
  language="en"
/>
```

This is an example, not a live endpoint. Use the declared Podcasting 2.0 namespace in your actual feed. Do not put account tokens, private storage links, or expiring pre-signed links into a public RSS document. Verify the intended access permissions; a private feed may require a different delivery arrangement.

Stage the asset and validate it **before** publishing the feed reference. After a failed upload, keep the previous working state; do not point the feed at a known missing file. When rotating older content, preview the candidate list on copies and verify references before removal. Do not regenerate a transcript merely because a publication URL expired if the original verified bytes are still available.

[TubeText Podcast Transcript input](https://apify.com/tubetext/podcast-transcript/input-schema) exposes subtitle output options, including WebVTT according to its current form. It provides upstream text, not a feed publisher or storage retention manager. Check the actual returned data and [pricing](https://apify.com/tubetext/podcast-transcript/pricing) before requesting a new run. This example uses fictional records; no actual episode was transcribed, uploaded or deleted.
