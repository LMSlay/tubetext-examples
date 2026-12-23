# Repair a damaged audio extraction without losing its source timeline

A recovery pass can decode audio beyond a damaged packet and still leave speech missing. If you need transcript timestamps for editing against the original video, check both the recovered duration and the mapping back to that video's timeline.

[Subtitle Edit issue #17882](https://github.com/SubtitleEdit/subtitleedit/issues/17882) is a concrete example of an AAC decoder format change interrupting audio extraction. The reporter's separate local retry reached a later point, but that does not establish full transcription of the original file. [Pull request #17980](https://github.com/SubtitleEdit/subtitleedit/pull/17980) proposes an optional recovery path that keeps later timing by inserting silence for skipped audio and checks for extraction that still ends early. As of December 23, 2026, the PR was open, not a released fix. Its author reports testing on constructed damaged recordings, not the original reporter's media. This guide does not implement or test that recovery path.

## 1. Preserve the original

Work only with recordings you are authorized to process. Keep the input identity, recording version, intended audio stream and original timebase unchanged. Save decoder logs as a separate artifact. A valid video container duration or a zero process exit code does not establish that every source audio interval was decoded.

If ordinary extraction fails, retry only with a compatible, approved recovery approach on a copy. Avoid repeatedly submitting the same unchanged input for transcription. A discarded packet's original speech cannot be recreated just by inserting silence.

## 2. Know whether the recovered audio retains or collapses missing time

For example, suppose a fictional 100-second recording has a damaged source interval from 38 to 40 seconds. After that interval, someone says the phrase "next chapter" at source time 80.000 seconds.

| Recovered artifact | Recovered file duration | Phrase timestamp in recovered audio | Source mapping and interpretation |
|---|---:|---:|---|
| A. Strict pass terminated early | 38 s | Absent | Partial decode; do not label the remaining recording silent |
| B. Retry inserts a 2-second placeholder | 100 s | 80 s | Timeline appears aligned; 38–40 s still unknown speech |
| C. Retry removes the missing interval | 98 s | 78 s | After the gap, 78 s maps to source 80 s; do not paste raw cues |
| D. Retry says success but loses the tail | 38 s | Absent | Still partial, regardless of success status |
| E. Healthy audio with a quiet tail | 100 s | 80 s | Last subtitle ending at 82 s is consistent with silence if independently listened to, not proof of failure |

These values are invented for clarity. A real decoder may skip variable spans, and a missing frame is not necessarily two seconds. In C, the mapping is piecewise: before 38 s the offset is zero; afterward add two seconds to recovered times. Do not apply a guessed global offset, silently stretch the transcript, or present this single-gap formula as valid for an unknown timeline. Verify the mapping against audio events at several positions on both sides of each known gap. If an interval cannot be located, mark its time or coverage unknown.

## 3. Check the transcript against the intended source

Keep two separate checks:

- Decode coverage: which source intervals were actually processed, which were lost or replaced by placeholders, which remain unknown, and whether the observed decoded timeline reaches the verified source end.
- Text coverage: whether expected speech in the processed parts appears at the right source timestamps. A real silent passage may have no subtitle. Placeholder silence is different: it is not evidence that the original speech was absent.

[TubeText Podcast & Video Transcript](https://apify.com/tubetext/any-video-podcast-transcript) returns transcript data for supported URL inputs. Its [public output schema](https://apify.com/tubetext/any-video-podcast-transcript/output-schema) describes `status`, `durationSeconds` (audio duration), `timestampedText`, `transcript`, `billedMinutes` and `error`. It does not document a per-packet gap map or certify the recovered audio's alignment to the original media. Treat `ok` as a reported result, not a claim of full source coverage. Keep recovery metadata outside the result, from your authorized extraction process. Do not label a missing passage as an actual silence without checking.

This is a reader-side static QA example, not an Actor feature or actual decoder/ASR test. No media was downloaded, repaired or transcribed. Check [current pricing](https://apify.com/tubetext/any-video-podcast-transcript/pricing) and the actual charge events before any paid rerun.
