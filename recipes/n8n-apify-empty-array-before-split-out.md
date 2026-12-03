# Count transcript rows before n8n Split Out drops the empty case

If an n8n transcript export has no spreadsheet row and no status message, check where the item count fell to zero. Split Out converts one item containing a list into one item per element. That works for rows, but an empty list has no elements to carry the source URL or a diagnostic into the next node.

## Branch on the list before splitting it

Start with a normalized envelope containing the source identifier and the row list. The field names in these examples are invented; map the actual response first.

| Normalized payload | Route |
| --- | --- |
| `{"source":"clip-a","rows":[{"text":"hello"}]}` | Validate the row, split the list, and preserve the source key. |
| `{"source":"clip-b","rows":[]}` | Keep a diagnostic item with source and row count zero. Check the run, filters and pagination before assigning a reason. |
| `{"source":"clip-c","error":"upstream_timeout"}` | Keep a failure/unknown diagnostic. A missing list is not an empty successful list. |

Put the list check ahead of Split Out, and send diagnostics to a separate output rather than the transcript table. Keep the source key with the row using the node's **Include** option when the field is on the original item. If your workflow already receives separate n8n items, don't add Split Out just because the HTTP response was originally an array.

[Always Output Data](https://docs.n8n.io/build/understand-workflows/workflow-components/work-with-nodes.md) can make a node emit an empty placeholder. That isn't a transcript and may not carry the source fields you need. Don't count it as one row or use it in place of a deliberate empty branch. See [Split Out](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.splitout).

For an existing TubeText workflow, [confirm Actor and dataset status first](n8n-transcript-http-status-vs-success.md); splitting only addresses the shape of an already retrieved response. This is a static example, not a claim that the existing workflow has this bug. No n8n workflow or paid Actor ran.
