# Keep podcast episode identity separate from audio versions

An episode can move URLs without changing the recording. It can also keep the URL and replace the recording. Use separate fields for the episode and the audio version so you don't transcribe duplicates or replace a transcript someone has cited.

[Apple's feed migration guidance](https://podcasters.apple.com/support/837-change-the-rss-feed-url) says to preserve the episode GUID even if its title or enclosure URL changes. Use the verified show identity plus episode GUID in your archive, not a GUID taken from unrelated feeds or the media URL alone. Reuse the show identity across a feed move only when you have verified that migration.

| Synthetic observation | Archive decision |
| --- | --- |
| Same show and GUID, new CDN URL, verified same recording | Keep the transcript and record the new source URL. |
| Same show and GUID, same URL, publisher confirms a corrected cut | Keep the old version and its citations. Check the corrected recording and create or verify a transcript for it. |
| Two conflicting items in the same feed reuse a GUID or enclosure | Hold for review; don't merge or republish. [Apple's availability guide](https://podcasters.apple.com/support/850-troubleshoot-podcast-availability) documents duplicate conflicts. |
| URL or duration changed, but the recording is unverified | Mark the revision unknown. Check publisher notes or compare authorized source audio before deciding. |

Record which audio version each timestamp refers to. Equal duration doesn't prove the same edit. A feed cache validator tells you about the feed response, not whether the enclosure bytes changed. Keep the previous timestamps available if they were published, and recheck quote anchors on the corrected cut.

[TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) documents RSS transcription and timestamps. Use only the recording you're authorized to process and verify the version separately. This is a static example, not a claim that the Actor detects revisions or a live retranscription.
