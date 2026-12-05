# A YouTube caption track can be processed but still be a draft

Seeing a caption track in Studio does not prove that a viewer or a public transcript tool can read it. Separate processing status, publication and what the intended audience can actually see.

1. For a channel you manage, check whether the intended language track is published. In [YouTube's captions resource](https://developers.google.com/youtube/data/reference/rest/v3/captions), a track may report `status=serving` while `isDraft=true`. The processing state alone does not make a draft visible.
2. If that track is intended to be public, have the channel owner review it and publish it in [YouTube Studio](https://support.google.com/youtube/answer/2734796). Then open the exact public watch URL without the editor session and check the intended language. A public automatic track in one language does not prove the intended human track is public.
3. Retry a caption-only export only after verifying what viewers can access. If the video or track is meant to stay private, do not change permissions to make the export work. Use an authorized owner export in the permitted environment instead.

**Synthetic example:** Studio shows an English track as processed but in draft. Signed-out playback offers a Spanish automatic track only. Record the English track as unpublished; don't infer it is missing permanently or pay to regenerate it if the reviewed file already exists. If it is later published and verified publicly, an export can be attempted with the intended language.

[TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast) documents preferred languages and optional audio fallback for supported public inputs. Keep fallback off for a caption-only check and verify the returned language. A missing track does not grant access to a creator's draft. TubeText Labs maintains the Actor. This is a static checklist, not an Actor run or a Studio change.
