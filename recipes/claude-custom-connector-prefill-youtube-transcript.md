# Open the TubeText YouTube MCP form in Claude

Use this when you want to add a single YouTube transcript tool to Claude without adding other tools to the same connector.

[Open Claude’s add-connector form](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=TubeText%20YouTube&connectorUrl=https%3A%2F%2Fmcp.apify.com%2F%3Ftools%3Dtubetext%2Fyoutube-transcript-fast)

1. Review the name **TubeText YouTube** and the address. The host should be `mcp.apify.com`, and the address should select only `tubetext/youtube-transcript-fast`.
2. Confirm the connector and complete Apify authorization if prompted. If the fields are empty after sign-in, open the custom connector form from Claude's Connectors settings and paste the address below.
3. Check the [Actor's pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing) before running it. For a first check, use the watch URL of one public video you have permission to process, rather than a playlist or channel URL.

```text
https://mcp.apify.com/?tools=tubetext/youtube-transcript-fast
```

| What you see | What to check next |
|---|---|
| Empty form after login | Paste the plain server address above. |
| Connector added but expected tool missing | Check Apify authorization and the `tools` parameter before submitting a video. |
| Tool ran but usable timed text is missing | Verify the returned video identity and inspect whether the result includes timed cues. |

The link fills in the form. It does not authorize Apify, run an Actor, or list TubeText in Claude’s directory. This example checks the URL encoding and selected tool only. No connector was installed or Actor run.

References: [Anthropic’s custom connector URL format](https://claude.com/docs/connectors/building/directory-vs-custom#share-an-install-link), [TubeText MCP setup](https://github.com/LMSlay/tubetext-mcp/blob/main/llms-install.md).
