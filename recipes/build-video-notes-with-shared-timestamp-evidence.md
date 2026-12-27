# Build video notes with shared timestamp evidence

A compact study note, an expanded reference and an action checklist can all use the same authorized transcript. Reformatting a note should not require fetching the video again or creating a new set of unrelated tags.

## Keep one source, three views

Save the transcript snapshot and a local evidence table before generating a note. For every evidence entry, record the video identity, transcript source and returned language, immutable snapshot version, time range and a short paraphrase. If the source has no reliable timestamps, mark the range unknown. Preserve the original context when a claim depends on earlier and later segments.

For a tutorial, separate the prerequisites, ordered steps, warnings and unknowns. For a news report, separate what the speaker alleges, the source or date they cite and what has been independently verified. A timestamp makes an assertion easier to check; it does not make it true. Do not invent a missing step, source or timestamp to make a stronger summary.

Choose how much detail to show **after** creating the evidence table. The brief view can contain a few selected points, the reference view can show the marked statements with context, and the checklist can show only reviewable actions with prerequisites. Keep an unreviewed item out of the action checklist rather than reporting it as completed.

### Synthetic tutorial evidence

This fictional source is a four-minute demonstration of organizing a collection of blank index cards. It is not a transcription of an actual video.

| ID | Snapshot | Start–end (seconds) | Observation | Kind |
| --- | --- | --- | --- | --- |
| E1 | demo-v1 | 12–25 | Prepare empty dividers before sorting | Prerequisite |
| E2 | demo-v1 | 48–65 | Group the blank cards by size | Step |
| E3 | demo-v1 | 76–91 | Leave space for future cards | Warning |
| E4 | demo-v1 | unknown | The best divider material is unclear | Unknown |

- **Brief:** Prepare the dividers (E1), group the cards by size (E2), and leave spare space (E3).
- **Reference:** Use E1, E2 and E3 with their ranges; include E4 as an unresolved question, not a verified fact.
- **Checklist:** Prepare empty dividers before sorting (E1); group cards (E2); check spare capacity (E3). Do not add a material recommendation from E4.

If a later revision changes the transcript, don't silently move any of these entries to the new snapshot. Validate or replace the evidence first. For the real source, generate playback links only from validated source-relative times. This example deliberately uses no real video URL.

## Reuse a curated tag list instead of creating new tags

Use a small, user-approved list of existing tags, not a private vault dump. For example, suppose the available tags are `study/methods` and `projects/organization`. Apply a suggested tag only if the normalized tag exactly matches the allowlist and is relevant to the content. An unknown tag can be kept in a plain-text review list; do not automatically create it or infer which nested tag to use. Avoid passing private notes or identifying information into external summarizers.

Obsidian's [tags documentation](https://obsidian.md/help/tags) uses a list for YAML tags and treats their spelling as case-insensitive. Follow the existing spelling from the approved list and use [properties](https://obsidian.md/help/properties) for small structured metadata. A fictional generated companion might use:

```yaml
---
source_id: demo
source_version: demo-v1
transcript_language: en
view: brief
tags:
  - study/methods
---
```

Store longer evidence in the note body, not a nested property. Keep the hand-authored note separate from the generated companion, as in [refreshing transcripts without overwriting notes](obsidian-refresh-transcripts-without-overwriting-notes.md). Review suggested tags without modifying the original note or taxonomy.

## Where TubeText fits

The [TubeText YouTube transcript output schema](https://apify.com/tubetext/youtube-transcript-fast/output-schema) documents video ID, URL, title, channel name, publication date, transcript language and source, timed text and optional start/end chunks. A previously saved authorized export can supply input for the manual workflow above. Record snapshot identity yourself; check that the returned rows are successful and that relevant times and coverage exist. None of this provides a verified summary, a vault integration, a curated tagging service or proof of factual accuracy. Review the source and available native transcript options first; if a new extraction is required, check current prices and optional AI costs.

The three views and tag decisions are synthetic text examples. No video was retrieved, no vault was opened, no Actor or AI summary run was paid for, and no native Obsidian or Logseq integration was tested.
