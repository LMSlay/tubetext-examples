# Use a TubeText Actor from an agent without signing up for Apify

If your agent already uses an Apify-supported payment method, it can buy a temporary prepaid token from Apify and use it to run a limited-permission Actor. If you already have an Apify account, the regular API-token route still works; you don't need a prepaid token.

## Before paying

- Pick one Actor and read its current events and pricing: [YouTube transcripts](https://apify.com/tubetext/youtube-transcript-fast/pricing), [Instagram Reels transcripts](https://apify.com/tubetext/instagram-reels-transcript/pricing), or [podcast transcripts](https://apify.com/tubetext/podcast-transcript/pricing). Each of these listings shows **Limited permissions**. Apify documents that this permission level is eligible for the prepaid route regardless of the Actor's pricing model.
- Check whether your agent can use one of the methods in [Apify's agentic payments guide](https://docs.apify.com/agents/payments). The card route documented there is currently limited to cards issued in the US. Other methods have their own provider, network or wallet requirements.
- Prepaid credit starts at **$1**, expires after **14 days**, and unused credit is nonrefundable. The upfront amount caps the available balance; it is not the per-video price or a promise that your job fits.

## If you choose the prepaid route

Follow [Apify's official instructions](https://agi.apify.com/) to obtain a token. Store it as a secret. Pass it as an Authorization Bearer token to the official Apify API, or to the [official Apify MCP server](https://docs.apify.com/mcp#agentic-payments) from a client that supports that header. This does not establish support in the separate TubeText MCP or OAuth-only clients.

Select a small first batch and choose a maximum run charge based on the Actor's current pricing and your own budget. Save the dataset or subtitle files before the prepaid account expires. An unauthenticated MCP search can help find an Actor, but it does not run it.

This guide checks public eligibility and the documented payment route. We did not purchase credit or run an Actor for this example, so it does not verify a real charge, transcript result or refund.
