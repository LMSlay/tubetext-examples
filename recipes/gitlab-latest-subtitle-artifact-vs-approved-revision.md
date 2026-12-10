# Keep a reviewed subtitle file separate from GitLab’s latest artifact

A branch link is useful for finding today's draft. It can deliver a different `captions.srt` after another successful pipeline, even though the URL and filename stayed the same.

Use a job-specific link for short-term review. The [GitLab Job Artifacts API](https://docs.gitlab.com/api/job_artifacts/#download-a-single-artifact-file-by-job-id) lets you retrieve one artifact from an explicit job. You can also copy the link from that job's details page. A job-specific link can still stop working if artifacts expire or are removed.

| Link or record | Use it for |
|---|---|
| Branch name + job name | Latest draft. The ref endpoint follows the latest successful pipeline by pipeline creation time. If a parent and child use the same job name, the parent wins. |
| Project + job ID + file path | The build that someone actually reviewed, while the artifact remains available. |
| Versioned package or retained release copy + file hash | Long-term delivery of reviewed subtitles. Use a new version for changes and verify the bytes. |

For each approved track record the video revision, subtitle language, timestamp origin, GitLab job ID, filename, and SHA-256 of the reviewed bytes. If the draft moves ahead, keep the approval on the older record until a reviewer approves the replacement.

## Reproduce the difference offline

Suppose both jobs export `captions.srt`, but job 205 changes the first cue's end from 2.400 s to 2.250 s. Compare the reviewed copy from job 204 with what you plan to hand off:

```sh
sha256sum reviewed/captions.srt current/captions.srt
```

Identical names and text are not enough: the changed end time makes the files hash differently. A differing hash means the bytes changed; it does not say what changed, so compare the cues before asking for a new approval. Check that the recipient can open the chosen version and that the file is still within retention. Keep private recordings and subtitles in a restricted project or other approved storage.

This example was verified with two synthetic SRT files. No GitLab pipeline or transcription Actor was run. See [GitLab artifact retention](https://docs.gitlab.com/ci/jobs/job_artifacts/) and [versioned generic packages](https://docs.gitlab.com/user/packages/generic_packages/).
