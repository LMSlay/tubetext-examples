# Instagram Collab reports: separate metric access from permission to transcribe

A brand may be able to read aggregate numbers for a collaborator's Reel without being able to retrieve its audio. Conversely, a permitted transcript does not provide shares or saves. Keep the two checks independent before a report is handed to an analyst or an AI workflow.

## Two different sources

- [Meta's collaboration documentation](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-facebook-login/collaboration) describes an authorized accepted collaborator reading another user's media. Its top-level collaborative media fields include `total_views_count`, `total_like_count`, `total_comments_count`, `saved_count` and `shares_count`. The media owner can suppress certain engagement fields. Carousel children are excluded from these fields; a removed collaborator loses access. These are scope and permission constraints, not evidence of zero engagement.
- The same documentation says a video URL can be omitted for licensed or copyrighted audio, copyright flags, or when the owner disables downloads for another user's Reel. A successful metadata response doesn't establish permission to retrieve audio. Respect those restrictions. If an authorized source file is independently supplied with appropriate rights, handle that under its own approved workflow; do not attempt to obtain media withheld by the platform.
- [TubeText Instagram Reels Transcript](https://apify.com/tubetext/instagram-reels-transcript) has a [public output schema](https://apify.com/tubetext/instagram-reels-transcript/output-schema) with speech text, opening line, optional timed text, creator/discovery fields and partial public counts. Its `playCount` is described for profile inputs. It is not a replacement for Meta's authorized collaboration reporting and does not document the full collaboration metrics above.

## Example intake sheet

These six records are invented. They illustrate downstream review, not actual API or Actor responses. Record provenance and observation time separately for metadata and transcript delivery.

| Media | Collaboration data | Views | Shares | Audio eligibility | Report outcome |
| --- | --- | ---: | ---: | --- | --- |
| R-A | Accepted, top-level, requested fields returned | 1200 | 11 | Rights confirmed, available | Metrics and permitted transcript eligible for review |
| R-B | Accepted, shares field absent | 870 | unknown | Download withheld by owner | Metrics only; do not retrieve audio |
| R-C | Accepted, views and shares returned | 450 | 0 | Licensed audio, URL omitted | Metrics only; zero shares is an observed value |
| R-D | Removed collaborator | unknown | unknown | Unverified | Access unavailable; no new metrics or transcript attempt |
| C-E | Carousel child, not top-level | unknown | unknown | Not evaluated | Keep the child separate; do not attach parent totals |
| R-F | Accepted, requested engagement fields returned | 300 | 2 | Rights not yet verified | Metrics only until permitted media is confirmed |

In this illustration, four top-level records have measured views (2,820 summed across those *distinct* media items), two rows have unknown views, and three top-level records have observed shares (13 in total). These are covered-record totals, not the campaign's complete counts or unique audience. Only one row qualifies for a new permitted transcript attempt, and even that depends on actual delivery.

## Checks before export

1. Keep the requester's authorization context and the media's stable identity separate from the public discovery profile. If another report already contains that same media, join its provenance rather than adding shared totals again.
2. Record missing fields as unavailable. Preserve a genuine numeric zero, as for R-C.
3. Never substitute public plays for authorized total views or a public like count for a hidden metric.
4. Missing media access does not invalidate an already-authorized numeric field. It does block a new audio retrieval attempt through that source.
5. A legitimate permission to process an available source is not proof that a transcript was delivered. Retain status and verified text from the exact result; an error or pending delivery is not a new transcript.
6. Keep rights-aware processing separate from engagement summaries and assess partial coverage before using the figures for decisions.

For direct public Reel links you are permitted to process, use the [Actor's input schema](https://apify.com/tubetext/instagram-reels-transcript/input-schema) and read the result's per-item status. Use the approved collaboration analytics system for restricted metrics, not the transcript Actor. If you need a single creative research sheet, join the separately authorized records only after checking identity, scope, time and access.

This is a static teaching example. No Meta or Apify request was made; no integration, price, delivery or permissions are guaranteed.
