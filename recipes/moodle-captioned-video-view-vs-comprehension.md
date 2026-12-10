# Check a captioned training video without mistaking “viewed” for “learned”

A Moodle activity marked complete is evidence that its configured criterion was met. It isn't evidence that someone watched a whole video or can repeat the workflow. Keep caption accessibility and the learning check separate.

## Try this on one captioned walkthrough

1. Write down the activity's actual completion rule before reporting results. A resource configured to complete when viewed has a different meaning from a quiz configured to require a grade; requiring a grade and requiring a passing grade aren't interchangeable.
2. With an authorized test account, open the page and leave without watching. Record the resulting activity state. In a separate pass, play the actual video and check that captions can be enabled, the first spoken instruction is present, and a cue near the end matches the video.
3. Ask a short task with an observable result. For a caption export walkthrough, give learners a tiny static SRT and a plain transcript of the same line. Ask which file preserves when the cue appears. Grade that answer independently of whether they opened the resource.
4. If a teacher overrides the completion mark, record the override separately from the learner's answer. Report “page viewed,” “captions checked,” and “task passed” as separate observations, not one completion-rate claim.

**Static example, not a Moodle or TubeText run:** an SRT cue stamped `00:00:12,000 --> 00:00:14,500` contains an explicit display interval. A plain transcript containing only the same utterance has no display interval. Neither file alone verifies that a student opened it or watched a video.

Source: [Moodle 5.2 activity completion](https://docs.moodle.org/502/en/Activity_completion) and [activity completion settings](https://docs.moodle.org/502/en/Activity_completion_settings). Available criteria depend on the activity and site settings.
