# Return a short preview and a reference for a long transcript

If an agent only needs to decide whether a transcript is worth reading, returning every cue in the initial tool response can bury the answer. Keep the complete transcript as an artifact and give that first step a small result.

## What the caller needs first

- A language tag, a cue count, and a few timestamped cues as a preview. Mark the preview as partial.
- A reference to the complete artifact, with its format and a clear way to retrieve it. Do not substitute a local file path when the MCP client runs on a different machine.
- A status that distinguishes a ready file from work still running. A run ID can help recover progress; it isn't itself a transcript.

For example, a synthetic clip with 340 cues could return the first three lines and a reference to the full VTT. Open that reference in the intended client and compare the first and last cues with the export. A preview by itself should not pass the test.

## Check the reference separately

The [MCP TypeScript SDK](https://ts.sdk.modelcontextprotocol.io/server#resourcelink-outputs) describes tool results that point to large resources without embedding them. If you are building your own integration, test that your client can fetch the resource. For private files, check that an unauthorized caller cannot retrieve the transcript; don't include a secret URL in logs or reusable examples. A JSON field containing a URL or a path does not by itself make that value an MCP resource.

If you're using the existing [TubeText YouTube transcript Actor](https://apify.com/tubetext/youtube-transcript-fast) through Apify, keep the run ID when there is one and see [how to check or recover the original run](apify-mcp-recover-actor-run-after-timeout.md). Apply preview and file handling in your own workflow using the outputs you actually receive. This is a static workflow example, not a claim that the Actor returns an MCP `resource_link` or that a live run was tested here.
