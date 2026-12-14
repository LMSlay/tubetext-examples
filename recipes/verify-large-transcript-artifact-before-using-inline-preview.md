# Verify the stored transcript before relying on an inline preview

A short transcript in an agent's chat window doesn't tell you whether the full result is saved elsewhere or whether the tail was lost. Confirm what the recipient can read before summarizing the whole recording or paying for another transcript.

In [yt-rust-mcp #77](https://github.com/AdrianBinDC/yt-rust-mcp/issues/77), a maintainer reports that both plain text and SRT for one video appeared as a short inline preview in their client. Those are observations from one setup, not a universal size threshold or a guarantee that another tool preserves the full result. [PR #85](https://github.com/AdrianBinDC/yt-rust-mcp/pull/85) has since merged size metadata and bounded reads into that repository. Confirm which version your client uses and what the recipient actually gets.

## Follow the same result through delivery

1. Check whether the response identifies a complete stored artifact. Compare the exact media, transcript revision, format, language and track with the requested result. Report lengths with units: characters, encoded bytes and cue counts are different. A size in characters can't be compared directly with a client limit in bytes.
2. Read the stored artifact only through a route the consumer is authorized to use. For example, [MCP supports resource links in tool results](https://modelcontextprotocol.io/specification/2025-11-25/server/tools#resource-links); a link does not itself guarantee that the client can read the resource. If it can't, use an approved export or label the available view a preview.
3. For segmented reading, verify that every segment is from the same revision and that the requested ranges join as expected. Preserve occurrence order and cue times. Check the start, at least one boundary, and the expected end against the actual stored result. Then separately check whether the stored result covers the requested recording; reading every stored cue does not prove the source transcript was complete.

**Invented example:** The preview shows cues 1–20 and the artifact claims 100 cues. Reads for cues 1–50 and 51–100 from the same version can account for all 100 stored cues. If the second read starts at 52, points to a different revision, or fails authorization, report partial or unavailable coverage rather than calling the preview the whole transcript.

Retrieve the existing authorized result first. Don't charge another transcription job just to fix an inline display limit, and don't claim a recovered excerpt is complete.

Static TubeText example. No client, media, remote resource or transcription provider was run.
