# Measure sponsor time in one podcast download

A sponsor mention in a transcript is a candidate, not an advertisement-duration measurement. Confirm the start and end against the audio, including music beds or a transition only if your measurement rule calls for it.

1. Record episode ID, retrieval time, exact audio version and full measured duration. Dynamic insertions can give two downloads of the same episode different ad timing. Never apply timestamps from one cut to another.
2. Mark intervals on the original audio clock. Track paid sponsor reads, promos and editorial mentions separately. Keep uncertain audio in a review queue rather than counting it as paid sponsor time.
3. Merge overlapping verified intervals before summing. Reject invalid or out-of-bounds intervals for review. Divide verified non-overlapping seconds by the duration of that exact file.
4. Report unverified sections and the rule used. If you assess only selected excerpts, do not label the ratio as full-episode ad load.

**Synthetic example:** In a 1,200-second file, verified paid reads are 00:15–01:00 and 00:55–01:10, plus 10:00–10:30. They occupy 85 seconds, or 7.08% of the file. A possible callout at 17:00 is awaiting review and is not included. These intervals say nothing about whether anyone listened or later purchased.

This is an offline review example, not listener-level attribution or a product capability claim. [Oxford Road and Podscribe’s methodology](https://oxfordroad.com/wp-content/uploads/2025/10/podloadZrvPhkaF0TcGI6Je_OXFORd_Whitepaper_PodLoadReportV9F-1-.pdf#page=8) separately describes episode ad load and tracking-based outcomes.
