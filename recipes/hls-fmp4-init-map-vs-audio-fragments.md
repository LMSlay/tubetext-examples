# Load the HLS fMP4 initialization section before decoding audio fragments

An HLS audio fragment may download successfully and still fail to decode on its own. If the media playlist uses fragmented MP4, look for `#EXT-X-MAP` before treating the fragment as silent or routing it to a different transcription provider.

1. Open the media playlist for the intended audio rendition. Find the latest `#EXT-X-MAP` that precedes the fragment, and resolve its URI relative to that playlist. Use the specified byte range if there is one.
2. Give the decoder the initialization section and the associated audio fragments, or open the media playlist in an HLS-aware decoder. The initialization section describes how to read the tracks; it is not an audio interval to transcribe.
3. If the playlist supplies a new map later, use it for the following fragments. After decoding, verify that the output contains the intended audio and record where it came from in the source timeline.

**Static example:** If `intro-init.mp4` is the map for `a01.m4s` and `a02.m4s`, fetching only `a02.m4s` can leave the decoder without track setup. If `interview-init.mp4` is declared before `a03.m4s`, use the second initialization section for `a03.m4s`. A change in map is not a reason to add extra time to the transcript.

References: [RFC 8216, Section 3.3: Fragmented MPEG-4](https://www.rfc-editor.org/rfc/rfc8216#section-3.3) and [Section 4.3.2.5: EXT-X-MAP](https://www.rfc-editor.org/rfc/rfc8216#section-4.3.2.5). The filenames above are illustrative; this example does not process a live stream.
