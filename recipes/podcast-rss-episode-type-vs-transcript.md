# Check whether an RSS migration dropped podcast episode types

If a bonus episode loses its label after a host move or feed rewrite, check the source item before retranscribing the episode. An episode's editorial type and its transcript are separate.

1. Compare the publisher-authorized RSS before and after the change. Match the same item by GUID where preserved, and verify the enclosure association and episode title. If the GUID changed, flag the match for review instead of guessing by episode number.
2. Inspect the namespaced `itunes:episodeType` element on that item. Preserve the original explicit type: [Apple distinguishes full, bonus and trailer](https://podcasters.apple.com/support/825-how-to-create-an-episode). If the old feed has `bonus` and the new one omits the field, record a metadata loss. Don't infer the old type from the title or from how the app labels the new item.
3. Compare transcript references and audio independently. A matching URL is not proof that audio bytes are unchanged; use a trusted checksum or the existing audio/version record where available. A lost label alone is not a reason to rerun speech recognition. If the RSS element is correct but the app still disagrees, investigate its feed refresh or presentation separately. Apple directs RSS-managed corrections to the feed host.

**Synthetic example:** The old and new item share GUID `ep-042-b` and a verified identical audio file. Only the old item contains `<itunes:episodeType>bonus</itunes:episodeType>`. Restore that metadata in the publisher's feed and keep the already verified transcript. Changing the transcript text will not recreate the tag.

[TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) accepts supported public RSS and Apple Podcasts inputs and documents transcript outputs with episode details. It does not repair a publisher's RSS feed. If audio really changed, verify the new version and review the [pricing](https://apify.com/tubetext/podcast-transcript/pricing) before retranscribing. TubeText Labs maintains the Actor. Static example only; no feed edits, Apple rendering or Actor run tested.
