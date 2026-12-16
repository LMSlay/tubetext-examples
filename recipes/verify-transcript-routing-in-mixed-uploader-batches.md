# Verify transcript routing in batches with more than one uploader

Before importing a batch of video transcripts, identify the uploader separately for each video. A playlist owner, the channel selected in the import dialog, and a channel's display name can all differ from the actual uploader.

1. Use a copied test queue with two videos from different known uploader IDs that share a display name. Add one video with missing or unknown uploader metadata. Record each stable video ID, verified uploader ID and expected destination before import.
2. Import all three together. The known videos should reach their respective destinations even if the batch starts from the same playlist or the display names match. Repeat after changing a display name or the input order. Keep the video ID with the transcript and verify that a re-import uses the same identity.
3. Test a conflicting manually selected channel. If the workflow hasn't defined how overrides or unknown channels are handled, route those rows to review. Don't silently guess, register a new channel or move any existing records. A missing or deleted source should remain distinguishable from a supported source with a confirmed uploader.
4. Inspect the saved rows, not just the success toast. Compare video ID, uploader ID, destination and transcript reference against the fixture. Confirm that unresolved items stayed unresolved and didn't disturb valid items from the same batch.

[Meridiano #523](https://github.com/anahelenasilva/meridiano-nestjs/issues/523) reports the wrong-channel filing problem. Nine synthetic routing checks covered same-name channels, missing and unknown metadata, and manual conflicts. This did not query YouTube, process a live batch or test the reported application.
