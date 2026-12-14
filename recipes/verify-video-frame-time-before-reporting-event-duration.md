# Verify frame times before reporting how long an event took

A shot boundary or average frame rate does not establish when an action started or ended. Use the time of observed frames from the exact video version, and report a range when the evidence only brackets an event.

[FitApp issue #158](https://github.com/nick-transition/fitapp/issues/158) requests consistent measurement from footage with different frame rates without guessing a transition that wasn't captured. That is a proposed workflow, not a released measurement capability. [FFmpeg's frame documentation](https://www.ffmpeg.org/doxygen/trunk/structAVFrame.html#details) distinguishes a frame's presentation timestamp and its time base from its sequence index. [Chrome's video-frame callback documentation](https://web.dev/articles/requestvideoframecallback-rvfc) notes that callbacks are best effort; a gap between callbacks alone doesn't prove missing source frames.

## Make the measurement traceable

1. Define a visible event before measuring it, such as an object first entering the frame. Record the exact source revision and the clock used. Use frame presentation time or validated player media time for that source, not an estimate from frame number divided by average FPS.
2. Check frames immediately before and after the start, end, and any separately measured transition. Mark where coverage is missing. A held image is not necessarily missing footage; a sparse set of observations cannot establish what occurred between them.
3. Subtract exact endpoints only if both boundaries are supported and they refer to the same ordered occurrence on the same clock. Otherwise, bracket each boundary. For example, a start between 0.10 and 0.20 seconds and an end between 0.70 and 0.90 seconds support an elapsed range of 0.50 to 0.80 seconds, assuming the occurrence and clock match.
4. If either endpoint is unbounded or footage was cut or the clock reset, leave duration unverified until you can resolve it. Confirmed endpoints on one continuous clock can support elapsed time across an interior gap; they cannot tell you what movement happened inside it.

| Evidence available | What to report |
| --- | --- |
| Verified start and end, same occurrence and clock | Elapsed time at supported precision. |
| Both boundaries bracketed, same occurrence and clock | Conservative duration range. |
| Elapsed endpoints verified but an intermediate phase isn't visible | Elapsed time only; mark the phase unverified. |
| Unknown end, mismatched clip, or discontinuous time base | Duration unverified. |

Use [TubeText Video Breakdown's shot-level output](https://apify.com/tubetext/video-breakdown-ai/output-schema) as a locator for review, not a substitute for original per-frame evidence. This checklist does not validate a specific clip, renderer, or model result.
