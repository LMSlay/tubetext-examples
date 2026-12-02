# Keep YouTube channel analytics together after a handle change

Use the YouTube channel ID as the key in your analytics history. Keep the handle as an observed label, not as the key. YouTube's [handle help](https://support.google.com/youtube/answer/15920820?hl=en-GB) says the old and new handle URLs can both work during the 14 days after a change; afterward the old handle is available for someone else.

## Resolve first, then join the snapshots

When using the [YouTube Data API](https://developers.google.com/youtube/data/reference/rest/v3/channels/list), use `channels.list` with `forHandle` to look up a current handle, or use `id` when you already have the channel ID. Store the returned channel resource ID alongside the input URL and observation time. Do not assume a handle that no longer resolves means its former channel was deleted.

| Fictional observation | Input handle | Resolved channel ID | What to do |
| --- | --- | --- | --- |
| Before a rename | `@example-old` | A | Start one series for A. |
| During the transition, if the two links resolve to A | `@example-old` and `@example-new` | A and A | Keep one channel; do not add the two view or subscriber counts together. |
| Later, if someone claims the old handle | `@example-old` | B | Start a separate series for B. Keep A's old records attached to A. |

If old exports contain handles only, don't backfill their historic identities using today's handle lookup alone. Preserve the row as unconfirmed unless you have a dated link, export or other reliable evidence connecting it to the same channel.

[TubeText YouTube Channel Analytics](https://apify.com/tubetext/youtube-channel-analytics/input-schema) documents channel IDs, handles and URLs as supported inputs. Once you know the stable ID, use that for repeat collection and retain the original handle separately. This example does not assume the Actor deduplicates every alias automatically.

Synthetic identities only; no channel lookup or Actor run was made.