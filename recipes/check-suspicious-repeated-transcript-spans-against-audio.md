# Review suspicious transcript spans against the original audio

Complete caption coverage can still contain words nobody said. A repeated phrase or unusual word timing is a reason to listen, not proof that the transcript is wrong. Review the flagged window before editing a master transcript or exporting captions.

## Synthetic control

Use an invented test recording with four distinct windows. The times below are on the source recording, not on an exported clip.

| Source window | What was actually spoken | Candidate transcript | Expected result |
| --- | --- | --- | --- |
| 00:10–00:13 | “Meet by the blue door” | Same phrase | Keep; reference for the false repeat below. |
| 00:38–00:42 | Pause and room tone only | “Meet by the blue door” | After listening, mark unsupported text and remove that cue or phrase only. |
| 00:53–00:58 | Repeats “Meet by the blue door” on purpose | Same phrase | Keep; another identical phrase is not automatically a duplicate. |
| 01:08–01:12 | “O deploy ficou para amanhã” | Same phrase | Keep; switching language is not an error when the audio supports it. |

## Verify and change only the reviewed span

1. Record the exact media/version, cue IDs and original times. Treat near-identical time starts, a repeated phrase or a script change as a review signal. Keep flagged-but-unreviewed separate from confirmed errors.
2. Listen to the original audio before and after the window to catch cut, overlap and seek offsets. If no audio resolves the claim, mark the span unverified. Don't replace a real phrase just because it looks unusual or because a second automatic pass disagrees.
3. Preserve the reviewed source. If needed and supported, retry an authorized extract of the questionable window, then align any local offset back to source time once. Listen to the candidate before replacing the confirmed error; keep neighboring cues and intentional overlap intact.
4. Re-export the deliverable, seeking to the repaired window and both genuine controls. Check original revision, text, time order and audio alignment. Report how many flagged spans were reviewed, corrected and unreviewed; neither a flag count nor a small verified sample establishes detector precision across the recording.

[video-policy #15](https://github.com/jbaruch/video-policy/issues/15) is a historical report of false text and a repeated earlier phrase. The issue was closed when checked; the original reporter did not review every flagged span. This example does not evaluate the project's fix or assert that any particular recognition setting works in general.

TubeText can supply source transcript material for its supported inputs. This is a synthetic checklist; no actual ASR, detector or selective retry was run.
