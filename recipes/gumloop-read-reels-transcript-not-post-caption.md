# Read the spoken words from a completed Reels run in Gumloop

Instagram's post caption and the words spoken in a Reel are different fields. If your agent needs spoken words, read the transcript from an existing Reels dataset rather than treating the text under the post as a substitute.

This is a static walkthrough with fictional data. No Gumloop agent, Apify run, or paid model was executed.

## Limit the connector to existing results

Open [Gumloop's per-tool approval settings](https://docs.gumloop.com/core-concepts/human_in_the_loop) for the [Apify MCP connector](https://www.gumloop.com/connectors/apify-mcp). Use Custom and verify the final tool configuration: allow only **Get Run** and **Get Dataset Items** for this job. Set **Run Actor**, **Run Task**, **Abort Run**, and other unneeded tools to **Never allow**. A prompt saying “don't run” is not a permission boundary. Don't give the agent the same credentials through a generic HTTP, shell, or browser tool. If you can't restrict tools in your setup, use a saved authorized export instead.

1. Provide the known completed run ID. Confirm the intended Actor, the exact run and its successful terminal status before reading its dataset. If the run failed or identity is uncertain, report that state instead of silently trying a different run.
2. Read the exact dataset ID returned by that run. Keep raw pages and their positions if using pagination. Match the intended Reel by shortcode; don't substitute the newest run or a different matching-looking Reel.
3. Use the [Reels output schema](https://apify.com/tubetext/instagram-reels-transcript/output-schema) to distinguish `transcript` from `caption`. Use the returned language when present. A no-speech row isn't a spoken transcript, a budget stop isn't no speech, and a blank successful row needs review. Return the post caption only if requested, clearly labeled as post text.

For example, a fictional post caption says “the easy way to bake bread,” but the exact row is `no_speech`. A useful answer reports no usable spoken text and, if needed, gives the post caption separately. It doesn't quote the caption as dialogue.

Share fictional examples only, not private run IDs, tokens, or actual customer text. [Gumloop credits](https://docs.gumloop.com/core-concepts/credits), model consumption, and Apify charges are separate. This method avoids starting another Actor; it doesn't make the integration free.

Nine local checks covered the two read tools, blocking start/abort, identity mismatch, blank speech, no speech, budget stops, and reporting an actual transcript. These checks do not verify live connector permissions, account access or billing.
