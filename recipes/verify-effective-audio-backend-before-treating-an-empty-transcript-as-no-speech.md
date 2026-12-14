# Check whether transcription ran before calling a video silent

An empty transcript can mean the operation skipped transcription, failed, reused a caption source with no text, or found no speech in the checked range. Verify execution before reporting a silent clip or paying to process the same audio again.

1. **Match the exact input and operation.** Record the source revision, selected audio track, checked time range, operation name, app version, and whether transcription or embedded caption reuse was requested. A different command returning text is useful comparison evidence, but does not show what the empty operation executed.
2. **Distinguish configured, selected, and executed.** A dependency check can pass without a backend configured. A request flag can say “transcribe” while the operation skips it. Inspect permitted logs or a result receipt to determine whether that specific path reused captions, started the authorized backend, completed, failed, or did not run. If the system does not expose it, mark execution unverified. Do not switch providers, credentials, or destinations without authorization.
3. **Check the source separately.** A missing audio track is different from a track without speech. Compare an authorized sample from the exact track and range with the output. If speech is audible despite an empty completed result, investigate recognition or track selection. If independent review confirms no speech, limit the conclusion to the checked range. Existing captions may have coverage gaps and do not prove audio was processed.
4. **Recover the missing step only.** Use approved existing text if it covers the same cut, language and range. Resolve a verified skip or configuration issue within the approved route before rerunning. When evidence is missing, report the uncertainty rather than claiming a successful blank transcript.

| Evidence for this exact operation | Label |
| --- | --- |
| Setup says ready; no proof transcription ran | Execution unverified |
| Operation explicitly skipped the backend | Skipped, not no speech |
| Backend reports failure | Failed |
| Backend completed, empty result, source review still missing | Empty result; speech unknown |
| Independent review confirms no speech in sampled range | No speech confirmed for that range only |

[Claude Video Vision issue #86](https://github.com/jordanrendric/claude-video-vision/issues/86) reports an empty result on one operation and text on another. The [versioned analysis path](https://github.com/jordanrendric/claude-video-vision/blob/v1.4.0/mcp-server/src/tools/video-analyze.ts#L219-L260) and [watch path](https://github.com/jordanrendric/claude-video-vision/blob/v1.4.0/mcp-server/src/tools/video-watch.ts#L217-L256) handle missing backend configuration differently. This checklist is not a runtime reproduction or a claim that a TubeText tool diagnoses other backends.
