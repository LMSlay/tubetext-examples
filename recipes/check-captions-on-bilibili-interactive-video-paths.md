# Check caption coverage on Bilibili interactive video paths

A subtitle file that matches the first ending does not prove coverage for a second ending. In [Bilibili's interactive-video guide](https://www.bilibili.com/opus/1146916045161758768), uploaded parts supply the media, but the story tree controls what the viewer sees after each choice.

For each path you need to deliver:

1. Play it and record the top-level video, the choices you selected, and the media segment that starts after each choice.
2. At each branch boundary, listen for or read a distinctive line just before and just after the choice. Match the caption to the chosen segment and its local time. Preserve each path separately rather than ordering the clips by their upload part number.
3. Mark each intended path **checked and matches**, **checked and missing**, or **not checked**. A common opening needs only one evidence copy if it is the exact same segment. Do not infer that a sibling branch was covered.

**Fictional example:** The opening offers “Library” and “Courtyard.” A delivered SRT contains the opening and Library dialogue. That checks one path; it says nothing about Courtyard. If the Courtyard path is intended for delivery, watch that branch and verify its own caption before billing or accepting it as complete.

The [TubeText Bilibili transcript schema](https://apify.com/tubetext/bilibili-video-transcript/input-schema) documents an SRT option, but does not establish interactive story-tree traversal or all-path capture. This is a manual QA checklist, not a tested interactive-video export.
