# Connect Docker-hosted n8n to TubeText's hosted MCP

If n8n already runs in Docker, keep that deployment. The [TubeText MCP bundle](https://github.com/LMSlay/tubetext-mcp#server-urls) runs on Apify, outside the n8n container. You don't need a TubeText image, another Compose service, or a new inbound port for this connection.

## Verify discovery before enabling transcript runs

1. Use the [n8n MCP Client Tool](https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.toolmcp) to connect to an external server. The MCP Server Trigger serves tools **from** n8n and isn't needed here.
2. If your installed node supports **Streamable HTTP**, use it with the [Apify metadata-only endpoint](https://docs.apify.com/mcp#use-without-an-account): `https://mcp.apify.com/?tools=fetch-actor-details`. No token is needed for this endpoint. If the node only supports legacy SSE, don't assume it can connect to a Streamable HTTP URL. Use a compatible client version or the [existing HTTP Request workflow](../n8n/youtube-tiktok-transcripts.json).
3. Verify that the tool list includes `fetch-actor-details`. Look up `tubetext/youtube-transcript-fast` to read its current schema and pricing without starting an Actor run.

## Connect one transcript tool

Use the published YouTube bundle endpoint and an n8n **Bearer** credential if you authenticate with an Apify token. Keep the token out of URLs, prompts, exported workflows, and shared Compose files. Use **Tools to Include** to select the transcript tool rather than exposing every Actor in the bundle. To retrieve existing YouTube captions without a fresh AI transcription, explicitly set `aiFallback: false`. Check the [current Actor pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing) and the supported run limits before starting. Caption-only requests can still incur charges.

| What you observe | What to check first |
| --- | --- |
| The node can't reach the metadata-only endpoint | Check outbound HTTPS from the n8n instance or worker executing the node, then check transport. Exposing another inbound port doesn't establish outbound connectivity. |
| Metadata works but the bundle asks for authorization | Check the selected n8n credential and endpoint. Don't add a token to the URL. |
| The bundle connects but the transcript tool is absent | Compare the bundle URL and the node's selected tools. Apify's `tools=` list replaces the server defaults. |
| The tool is listed but no usable transcript was delivered | Check Actor run status and original output before retrying. A new run can incur its own charges. |

This checklist is based on public documentation, not a live Docker/n8n test. Tool discovery, usable transcript delivery, and billing are separate checks.
