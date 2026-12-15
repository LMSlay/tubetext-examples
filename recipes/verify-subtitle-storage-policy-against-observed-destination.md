# Verify subtitle storage policy against the observed destination

A setting that says “save next to media” describes the intended location. It does not prove where a particular batch writes its subtitles, indexes or temporary files. Verify the job’s actual destination before processing a large library.

1. **Record the intended placement.** For the specific job and library, identify the expected folder and the backing volume. Distinguish deliverable sidecars, metadata or indexes, logs and temporary files; they need not share a destination. A path that looks remote inside a process is not proof it is backed by remote storage.
2. **Use an authorized, representative sample first.** With a disposable fixture in an approved test environment, compare the destination listed by the job with the file that actually appeared. Verify the identity, language and expected bytes or contents of the sample output. A share being writable for another job doesn't prove that this job writes there.
3. **Check each affected volume.** Record the volume with the completed output and any storage used during processing. Estimate both peak scratch space and final retained files across the intended batch; a single small text track is not representative of every format. Leave headroom for other work. If the actual mount or peak usage is unknown, don't infer capacity from the free space on a different drive.
4. **Stop before scaling an unexpected result.** Preserve existing media and metadata. Compare job-specific destination and the storage policy before deciding on a separate fix. Do not delete a metadata directory, move shared files or broaden permissions to force the result.

| Observation | Decision |
| --- | --- |
| Job wrote to the intended backing volume and sample is valid | Sample verified; assess scratch and retained capacity before batching. |
| Path label looks correct, but underlying volume is unknown | Destination not verified. |
| Completed subtitles appeared on a different volume | Hold scale-up and reconcile storage policy. |
| Output volume has room but scratch volume may not | Check peak usage before proceeding. |
| Known small sample passes, larger formats were not assessed | Don't generalize the space estimate. |

**Example:** A fictional job is configured to store sidecars with media on a share. The sample subtitle opens, but its observed path is on a local metadata volume. Record it as a destination mismatch even if the share has plenty of room.

[Jellyfin issue #18941](https://github.com/jellyfin/jellyfin/issues/18941) reports unexpected subtitle writes on the metadata volume during bulk extraction. The report does not establish the cause or independently verify the reported disk usage. This checklist was exercised against 12 synthetic decisions; no live files, mounts or job settings were changed.
