# TubeText MCP lists transcripts but not comments: check the copied URL

If transcripts are available but comments aren't, inspect the Apify URL actually active in your client before changing authentication. A shared directory can show a bundle name and offer multiple endpoint variants. Those links need not select the same tools.

[Apify's MCP documentation](https://docs.apify.com/mcp) explains that the `tools=` query selects Actors and that directly selected Actors use the `username--actor-name` tool name. For the TubeText comments Actor, the direct selection is `tubetext/youtube-tiktok-comments-api`. Its expected tool name is `tubetext--youtube-tiktok-comments-api`.

## Compare the URLs, not the bundle names

| Credential-free URL fragment | What this tells you before connecting |
| --- | --- |
| `tools=fetch-actor-details,tubetext/youtube-transcript-fast` | The transcript Actor is selected. This fragment does not select the comments Actor. |
| `tools=fetch-actor-details,tubetext/youtube-transcript-fast,tubetext/youtube-tiktok-comments-api` | Both direct Actor tools are requested. This still does not prove that your client connected or that a run succeeded. |

Use the current bundle from [TubeText's maintained MCP README](https://github.com/LMSlay/tubetext-mcp#connect) if you want the full curated set. Check the active URL after saving: some clients have more than one configuration source. For VS Code, see [why the selected session can see a different tool list](vscode-copilot-mcp-configured-but-tools-missing.md).

If authentication is needed, use your own Apify account through a supported OAuth client or your own Apify token in the authorization header. Don't put a token in the URL or ask a directory or tool publisher to send you theirs. After your own authorized connection, check the tool list and stop when the expected name appears. A successful handshake or sign-in challenge alone does not demonstrate that the tool is listed. Listing it does not require executing it; actual runs can incur [Actor charges](https://apify.com/tubetext/youtube-tiktok-comments-api/pricing).

Static setup example. No endpoint login, tool discovery call, or Actor run was performed for this guide.
