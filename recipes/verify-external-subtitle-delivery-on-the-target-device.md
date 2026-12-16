# Verify external subtitle delivery on the target device

A valid SRT or WebVTT file and working embedded subtitles do not prove that the external track reaches the viewer. Use an owned test video and a synthetic cue to check the exact delivery path.

1. **Source:** Validate the sidecar bytes locally. Put a distinctive cue at a known time. Keep the same video revision, language, and cue when comparing devices.
2. **Delivered track:** On the target platform, confirm whether the selected external track is actually fetched. If you control the delivery service, check its response status, payload, and expected subtitle format. A successful response from a different endpoint does not validate subtitle delivery. Keep credentials and signed URLs out of diagnostic exports.
3. **Playback:** Select the external track and watch the known cue at its timestamp. Compare an embedded control and, if useful, the same target device on another permitted network. Also record client and service versions. Change one variable at a time when possible.

| Observation | Next step |
| --- | --- |
| Source malformed | Correct the file before testing delivery. |
| Source valid, external delivery returns an error | Investigate the delivery path; don't regenerate the transcript. |
| Expected response returned, cue not visible | Verify the selected track, renderer support, and timing. |
| Same device works on another network | Record the network difference, but don't treat it as a universal cause. |
| Embedded cue works, external cue never fetched | Check external track discovery and selection separately. |
| Instrumentation unavailable | Record visible playback only and mark the delivery stage unknown. |

This is a static checklist, not an app test. In [Stremio issue #3027](https://github.com/Stremio/stremio-bugs/issues/3027), embedded captions worked and external delivery failed for the reporter on an affected network. Follow-up comments point to a network-dependent trigger. They do not establish a universal root cause or a released fix.
