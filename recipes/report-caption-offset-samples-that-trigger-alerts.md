# Report the caption timing samples that triggered an alert

If a timing alert is decided by the spread across a set of samples, listing only the first and last can hide the evidence. Report the actual samples used by the verdict. Agreeing endpoints do not prove the middle is aligned.

## Show why the check fired

1. Record the exact media revision, subtitle track, sample times, and sign convention. In the examples below a positive offset means the subtitle is late relative to its matched audio. Match the same words or event at each time. Mark uncertain matches, silence or overlapping speech before deciding which samples count.
2. If the rule uses spread, record the minimum signed offset and its timestamp, the maximum signed offset and its timestamp, and the difference. Include the rule and threshold, plus how many samples were accepted. If the verdict uses a fitted trend or some other statistic, cite that evidence instead; these are not interchangeable.
3. If one sample drives the alert, replay that part and check adjacent cues independently. An isolated bad match, a local edit, and a consistent trend call for different follow-up. Do not apply a global shift just because a spread rule fired.

| Synthetic samples | What a useful alert says |
| --- | --- |
| 00:30 −0.10 s, 04:00 +1.45 s, 08:00 +0.10 s | Spread 1.55 s: min at 00:30, max at 04:00. Recheck the middle; not proof of steadily increasing drift. |
| 00:30 +0.50 s, 04:00 +0.50 s, 08:00 +0.50 s | Spread 0.00 s; captions are consistently late in these samples. A spread-only check does not catch the offset. |
| 00:30 −0.20 s, 04:00 0.00 s, 08:00 +0.70 s | Spread 0.90 s; directional across these samples. Check more points before generalizing. |

Keep the samples available alongside the alert. If a manual review invalidates the extreme sample, show the old decision and recompute on the remaining valid samples; do not silently reuse the old result. Too few valid matches should be reported as insufficient evidence.

[auditarr #88](https://github.com/chrizantoz/auditarr/issues/88) reports that a verdict used the spread of all samples while the message listed only the first and last. This static fixture checks reporting logic; it does not reproduce the app or establish why any sample was off.
