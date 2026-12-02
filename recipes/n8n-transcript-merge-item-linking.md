# Match n8n transcript results by video ID, not row position

If one video returns no usable transcript, a result list can have fewer rows than the input. [n8n's Merge documentation](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.merge/) explains that **Combine by Position** pairs equal indexes, while **Matching Fields** pairs equal key values. A position merge can attach a transcript to the wrong video after filtering or reordering.

### Fictional batch

| Requested video | Saved result | What the report should say |
| --- | --- | --- |
| A, first | No usable result row | Unresolved |
| B, second | B is first in the filtered result list, with text | Transcript for B |

A position merge assigns B's text to A in this example. A key-based join attaches it to B and keeps A unresolved.

1. On both sides, keep the confirmed platform and stable single-video ID. Match both fields, or use a composite key such as `youtube:ID`. Retain the original request link separately.
2. Use **Combine → Matching Fields**. If the report needs every request, use the output option that enriches the request input without dropping unmatched requests. Verify duplicate keys before merging: if the result can include different languages or multiple rows for one video, select the intended row with a documented rule or keep it as a separate group.
3. Check status and nonempty text after the join; matching a key does not turn a diagnostic row into a delivered transcript. Review unresolved requests in the saved run output before retrying.

For authorized public videos, the [TubeText YouTube Transcript output schema](https://apify.com/tubetext/youtube-transcript-fast/output-schema) documents the returned video ID. An alias or timestamped URL can still refer to the same video; for that case see [the input-link checklist](n8n-check-youtube-input-result-links.md). Don't apply the single-video key to playlist or channel inputs without expanding them first. This is a static walkthrough, not a change to the TubeText workflow, a live execution, or a paid Actor run.
