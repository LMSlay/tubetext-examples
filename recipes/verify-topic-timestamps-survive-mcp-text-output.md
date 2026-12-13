# Verify that topic timestamps reach your MCP client

Before using a topic label to make a chapter link or cite a quote, check what the client actually receives. A relevance score for the whole recording does not tell you when a topic was discussed.

[AssemblyAI MCP issue #255](https://github.com/AssemblyAI/assemblyai-mcp/issues/255) reported this difference using a mocked upstream response. At the commit in that report, the [tool returns both text and a structured result](https://github.com/AssemblyAI/assemblyai-mcp/blob/cc2ae1a8cf95c1779fbabf993548678176c57998/src/tools/get-transcript.ts#L95-L115), but its [topic text formatter reads the summary](https://github.com/AssemblyAI/assemblyai-mcp/blob/cc2ae1a8cf95c1779fbabf993548678176c57998/src/transcript-sections.ts#L270-L280). That illustrates why inspecting the producer alone is insufficient. The [MCP tools specification](https://modelcontextprotocol.io/specification/2025-11-25/server/tools#structured-content) recommends a serialized text representation for compatibility when returning structured content; check what the particular tool and client actually expose.

## Run a small receiving-side check

1. Use a short, authorized recording with a known phrase. Note the media revision, the offset origin, and whether the timestamps are seconds or milliseconds.
2. In a development session, compare the tool response with the fields the downstream workflow can actually read. Check the rendered text and structured result separately. If you can only inspect the UI, record that limit rather than assuming what the client dropped.
3. For each chapter link or citation, require a topic tied to a specific range and check that the recording at that range supports the claim. Keep whole-recording scores separate from segment labels and evidence.
4. If the client only exposes a summary, show the topic without a timestamp. Use a verified timed transcript from the same media revision if you need to locate the supporting passage. If only some segments survive, mark coverage as partial.

## What a pass looks like

Fictional example: a summary lists “Shipping estimates: 0.88.” A segment separately says “The first batch ships next Tuesday,” from 31,250 to 34,400 milliseconds after the audio begins. If the receiving client can read those fields and playback confirms the phrase, a link to 31.250 seconds is supported. If it only receives the score, no chapter link is supported. Check that the player uses the same cut before reusing the range in a video.

Keep any excerpt short and authorized. A bounded sample can test whether the fields survive without pasting a full transcript into logs or prompts. This is an output verification checklist using fictional data, not a live integration test.
