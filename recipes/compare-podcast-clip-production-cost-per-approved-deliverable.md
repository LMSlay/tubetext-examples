# Compare podcast clip production cost per approved deliverable

When a weekly show needs six to eight short videos, the cheapest full-episode transcript is not necessarily the cheapest way to finish the clips. Measure the whole job, including searching for moments, editing, verifying names, reframing, rendering, and review.

## Use a fixed acceptance checklist

Choose the same authorized source episode and desired deliverables for each workflow. Record source-media revision, episode duration, required aspect ratio, target length, and the number of clips requested. Before counting a clip as ready, require:

- Source timestamps and enough preserved context that the clip's meaning matches the recording.
- Verified caption text, particularly guest names and uncommon terms; unresolved words remain marked for review.
- Playback review of the final crop and readable captions. The audio transcript alone cannot confirm that both speakers remain visible or that rendered captions are correct.
- A playable delivered video accepted under the same review criteria.

The [TubeText podcast transcript input schema](https://apify.com/tubetext/podcast-transcript/input-schema) documents timestamped text and optional subtitle output. This can be an input to clip selection or caption correction, but it is not a final clip renderer. Existing publisher-provided transcripts may already meet some requirements; [Apple Podcasts documentation](https://podcasters.apple.com/support/5316-transcripts-on-apple-podcasts) describes automatic transcripts and publisher-provided subtitle options. Check permitted access, source version and timing before paying to regenerate text.

## Record actual effort and charges

Use one row per episode and workflow. Count manual time for moment selection, caption QA, editing, failed attempts, and review. Automated processing duration and staff active time are different measures. Include actual service charges, allocated monthly subscription cost using a stated basis, and relevant export/storage costs. Do not include a full monthly subscription for every episode unless the subscription was incurred solely for that episode.

### Fictional illustration

Assume an internal labor rate of $24/hour, and eight deliverables requested from the same two-hour episode. The fee column is entirely hypothetical, not supplier pricing.

| Workflow | Allocated service fees | Active staff minutes | Candidates | Approved usable clips | Total cost | Cost per approved clip |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| A | $2 | 100 | 8 | 5 | $42 | $8.40 |
| B | $9 | 75 | 8 | 7 | $39 | $5.57 |
| C | $3 | 20 | 8 | 0 | $11 | Not defined |

Formula: total cost = fees + (active minutes / 60) × labor rate. Divide by approved clips only when at least one is actually accepted.

B has a lower hypothetical cost per approved clip than A despite higher service fees. Neither workflow has yet produced the requested eight outputs. C is not free on a per-deliverable basis: it consumed resources and delivered nothing acceptable. A fair decision should also compare cost and completion time for fulfilling the remaining requested clips to the same standard.

This is a static workflow-accounting example, not a measured provider comparison or an Actor result. No clips were generated, no paid service was called, and no savings are guaranteed.
