# Hand off timecoded clip candidates for editor review

A candidate list is not a set of clips. Give the editor enough evidence to decide without making them search through the entire recording again.

For each candidate, record the exact source and cut/version, start and end on that source's clock, a short reason, and the surrounding context to check. Keep editorial approval separate from time-range validation.

| Candidate (synthetic) | Source interval | Why it is worth reviewing | Editor decision |
| --- | --- | --- | --- |
| A | 02:10–02:34, source edit 03 | Speaker states the problem and shows the result | Approve on edit 03 after verifying the visual |
| B | 04:07–04:27, source edit 03 | Short answer ends on a clean beat | Extend: preceding question is needed to understand it |
| C | 19:40–20:05, source edit 03 | Closing takeaway | Hold: source ends at 20:00; recheck rather than silently clipping the range |

Before handing anything off:

1. Reject inverted, zero-length or out-of-bounds ranges. Confirm that timecodes belong to this exact cut, not the original upload or a re-edited copy. A new cut needs remapping and review.
2. Check speech and visuals separately. A transcript quote can support wording but does not prove the demo or result appears in the interval.
3. Record who decided, which interval and cut they reviewed, and whether context is still missing. Never transfer approval to a revised interval automatically.
4. Measure approved clips and editor review time per approved clip. Track approvals separately from eventual renders and publications.

This is a static handoff example, not a rendered clip or a TubeText API contract. For a real editorial workflow separating review from publication, see [Descript's HubSpot Media case](https://www.descript.com/customers/content-repurposing-hubspot).
