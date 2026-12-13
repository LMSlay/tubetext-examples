# Verify that playlist exports stop before model calls

When a user asks for a CSV inventory of a YouTube playlist, writing the file is only half of the test. Also verify that the workflow stops before model inference if the user didn't request it.

## Why check both

[Fabric #2410](https://github.com/danielmiessler/Fabric/issues/2410) reports that a playlist export can write the CSV but leave an empty result for the caller. In the [pinned export branch](https://github.com/danielmiessler/Fabric/blob/5e574777618c0e6869e8817316662a558ea62a18/internal/cli/tools.go#L21-L50) and [caller](https://github.com/danielmiessler/Fabric/blob/5e574777618c0e6869e8817316662a558ea62a18/internal/cli/cli.go#L98-L119), an empty result can allow execution to continue instead of stopping. The [pinned test](https://github.com/danielmiessler/Fabric/blob/5e574777618c0e6869e8817316662a558ea62a18/internal/cli/youtube_playlist_test.go#L68-L93) checks the file from the helper, but does not prove the full command avoids a model call. This is evidence of a possible execution path, not a billing receipt.

## Test at the command boundary

1. **Separate the two modes.** Export-only should produce an inventory and return a handled result. An explicitly requested analysis can use a model after its own checks. Don't use an empty message or the presence of an API key to decide what the user asked for. A CSV with video IDs is not a transcript.
2. **Check the output before calling it complete.** Use a fictional playlist and a temporary location. Check the CSV columns, expected IDs, and empty or partial outcomes. Validate output destinations first: separate the inventory path from analysis output and reject accidental overwrite. On any retrieval or write failure, report the failure rather than falling through to inference.
3. **Count downstream calls independently.** Stub the playlist fetcher and model client. Run the full entry point, assert the expected file or error, and assert zero attempts on the model client for export-only. Also verify no external fallback path is taken. A unit test that only calls the exporter can't catch everything a caller does afterward.
4. **Keep the explicit analysis path working.** With a separate fictional fixture, assert that analysis is reached only when requested and that each requested artifact has its own destination. A successful model response does not prove the CSV was safely written, and zero model calls does not mean zero network, platform, or storage costs.

### Fictional test matrix

| Request and observed condition | Accept only if |
| --- | --- |
| Export inventory, two playlist items | CSV has the two expected IDs, command stops, model attempts = 0. |
| Export inventory, approved empty fixture | Empty is reported distinctly from fetch failure, model attempts = 0. |
| Export inventory, destination unwritable | Clear write error, no analysis, model attempts = 0. |
| Export plus explicitly requested analysis, both outputs share a path | Collision is rejected before analysis or destructive writes. |
| Export plus explicitly requested analysis, two valid paths | The inventory stays intact and the analysis path is allowed under the caller's settings. |

This is an orchestration check with fictional inputs. It doesn't require TubeText or a live inference call.
