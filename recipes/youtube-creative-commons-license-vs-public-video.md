# A public YouTube video is not necessarily licensed for transcript republication

**Check permission before putting a transcript in a public corpus.** Being able to watch the video, fetch its captions, or generate a transcript does not on its own establish that you can republish the words.

[YouTube's license guide](https://support.google.com/youtube/answer/2797468) distinguishes its standard license from the Creative Commons Attribution option. In the [YouTube video resource](https://developers.google.com/youtube/data/reference/rest/v3/videos), `status.privacyStatus` and `status.license` are different fields. A `public` record may have the standard `youtube` license, or may show `creativeCommon`.

| What you saw | Next step for your public dataset |
| --- | --- |
| Public video, standard license, no separate permission | Do not add the full transcript on the basis of visibility. |
| Public video, Creator's Creative Commons Attribution label, no conflicting evidence | Verify the exact license and covered material. Keep attribution and any required change notice with the authorized text. |
| Public video, license not captured or appears inconsistent | Mark the rights status unknown and leave the text out until verified. |

These are hypothetical records. A video label is not proof that the uploader controls every guest clip, excerpt, or other third-party work included in it. Check the exact portion and any separate restrictions. A reuse license is also not permission to bypass access controls or ignore the service's access terms.

## Keep the rights evidence with each transcript

Record the video URL and ID, title and creator, license and source of the rights evidence, when it was checked, and whether your text was edited or translated. For attribution use the applicable license terms: [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/) is an example, not an assumption about which version an upload uses. Keep the attribution with the transcript, not only in an internal spreadsheet.

Check first whether the creator already provides an authorized transcript. [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast/input-schema) can produce text and optional SRT for supported sources, but the output is not a license check or proof of rights. No videos were downloaded, transcribed, or republished for this example.
