# Verify subtitle files before counting a channel batch as downloaded

If your log says “24 downloaded” but the output folder is empty, the counter may measure attempts or successful metadata calls. Count usable, current subtitle files instead. An open [ChannelHoarder report](https://github.com/sworcery/ChannelHoarder/issues/58) shows this failure in practice: an English caption track used `en-US`, the workflow looked for `en`, and no file appeared despite the success count. The checks below work on outputs you already have permission to inspect. They don't change a downloader or run an Actor.

## 1. Decide what language is acceptable

- For an **exact** request for `en`, match `en` case-insensitively. Don't silently treat every regional track as equivalent.
- If you explicitly accept **the English language family**, permit `en` and tags whose first subtag is `en`, such as `en-US` or `en-GB`. Don't use a loose text prefix or relabel regional tracks as `en`. Record both the requested and actual tag. If several tracks match, record the stated preference used to choose one.
- Preserve track origin too: published, auto-generated, speech-to-text fallback, or unknown. A matching language doesn't imply the right origin. See the [language range spec](https://www.rfc-editor.org/rfc/rfc4647#section-3.3.1).

## 2. Count only verified deliverables

| Observation | Status |
|---|---|
| Run not terminal, or a timed-out launch has not been reconciled | Pending; look up the exact Run ID, don't start another copy. |
| No track inventory, or language not reported | Unknown; don't claim there are no matching captions. |
| Track inventory is known and nothing matches your policy | No matching track. |
| Expected file is absent, empty, header-only, or unreadable | No usable subtitle yet. |
| File belongs to a different video, revision, or prior job | Wrong or stale file. |
| Correct current video, accepted language, allowed origin, and parsed cues | Count one verified output for that requested deliverable. |

Use the run's output folder or manifest to link each file to the exact media ID and run. When a revision is known, check it too. A filename timestamp alone is not sufficient proof. Parse the requested format and verify at least one nonempty, valid timed cue; a WebVTT header by itself is not a cue. For length-sensitive work, spot-check late cues and the timeline as well: one valid cue does not prove full coverage. Keep task errors as a separate status rather than hiding them under missing files.

For a batch of 24 synthetic requests with 20 verified files, 3 known language mismatches, and 1 empty file, report **20 delivered, 3 unmatched, 1 empty**. A retry shortlist should exclude verified and still-running jobs.

If you're reading [TubeText YouTube Transcript API](https://apify.com/tubetext/youtube-transcript-fast/api) output, check the documented fields and actual response before exporting. A transcript text field is not proof that an SRT or WebVTT file was generated. Check [fallback and limits](https://apify.com/tubetext/youtube-transcript-fast/input-schema) before any paid retry. The examples are offline and fictional; they do not verify any live tool's language selection or file export.
