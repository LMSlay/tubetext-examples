# Verify the media in an X quote post before attributing its transcript

A quote post can contain a video of its own and refer to another post that also contains a video. Even when two outputs are present, both can resolve to the same media item.

## Record the requested attachment, not just the wrapper post

The [X developer reference](https://docs.x.com/xdks/typescript/reference/clients/stream) distinguishes a post's own attachments from attachments of referenced posts. For authorized research, keep the parent post ID or permalink, its relationship to the referenced post, and the exact expected media identity where available.

The [TubeText X Video Transcript](https://apify.com/tubetext/twitter-x-video-transcript) publicly documents transcription of videos in public post links. Its [output schema](https://apify.com/tubetext/twitter-x-video-transcript/output-schema) includes input, URL, duration, transcript and other optional metadata, but does not document separate native attachment keys or an exhaustive recursive quote-post traversal. Do not assume every referenced clip will be returned.

## Confirm what was actually transcribed

Use independently authorized source information to match each expected media object to the output. Duration and spoken text can help detect discrepancies, but neither duration nor page permalink alone is a unique media identifier. A known media key or a separately verified media reference is stronger evidence. If the mapping is unavailable, label it unresolved.

Here is a fictional validation case:

| Expected media | Relation | Expected duration | Returned result |
|---|---|---:|---|
| A | Own attachment of post P | 11 seconds | No verified match |
| B | Attachment of referenced post Q | 22 seconds | B, 22 seconds, returned twice |

There are two result rows, but only one unique verified attachment; A is missing and B is duplicated. Stop attribution of A until it is resolved. Conversely, if P and Q independently reference the same verified media object, preserve both relationships without counting the audio as two independent assets. Distinguish duplicate deliveries from separate sources of the same words.

[Parabolic issue #1833](https://github.com/NickvisionApps/parabolic/issues/1833) describes a real historical instance of duplicate downloads after two differently timed clips were discovered. The issue was closed with a reported fix; it is not a current TubeText defect or evidence that TubeText supports the same input traversal.

## Export the research record

Keep each verified transcript with its media reference and owning post, not merely the post through which you discovered it. Separate post copy, quote commentary and spoken transcript. A missing attachment is an unknown coverage state, not a video with no speech.

This is an evidence-checking method for already-authorized source material or exports, not instructions to retrieve private, deleted or otherwise inaccessible media. No live video or Actor was run for the illustration.
