# Queue captions once when a device first sees a video

If the home feed and the player both report the same video, save one decision before starting caption work. Removing duplicate rows from the final export cannot undo an extra transcription request.

## Decide whether to queue the video

1. Get the owner, stable video ID and stable channel ID from the authorized event. Look up that owner's enabled rule for the channel. A feed item is an observation, not proof the video was just published. Don't backfill old observations unless the owner asks for it.
2. Check whether usable captions or text already exist for the intended language and whether a matching manual or automatic job is active. Keep existing work; don't replace a reviewed track or create a second job just because the player opened.
3. Atomically record one automatic decision per owner and video. If your workflow intentionally produces multiple languages, define a separate language policy rather than letting device settings accidentally create more jobs. If the queue is separate from your database, record a pending job in the same transaction as the decision, then let the worker pick it up with a stable job ID. A separate claim followed by an unprotected queue write can lose work on a crash; an unguarded queue write can add it twice.
4. Keep the manual path available. A failed or cancelled automatic job should stay visible and should not silently restart on the next view. Disabling a rule stops new automatic jobs, not jobs the owner already requested.

## Check with two device events

These are static cases, not a live device or Actor run.

| Input sequence | Expected new automatic jobs |
| --- | ---: |
| Feed sees a video, then the same user opens it | 1 |
| Two devices report it for the same user at nearly the same time | 1 |
| A usable caption already exists or a matching manual job is active | 0 |
| A failed or cancelled automatic job is followed by a new view | 0 |
| The rule is disabled before the event | 0 |
| Two owners with enabled rules each see the video, with no reusable output | 1 per owner |

[u-tubot's channel-caption request](https://github.com/evrenesat/u-tubot/issues/620) illustrates the distinction: use device feed/open events and the existing caption queue, not periodic channel polling. This recipe doesn't implement or claim compatibility with that project.

If your authorized workflow needs text from an individual YouTube video, [TubeText's output schema](https://apify.com/tubetext/youtube-transcript-fast/output-schema) documents fields such as `videoId`, `language`, `source` and `transcript`. Check that the result matches the video and contains usable text before marking it ready. That text step doesn't supply the device events, channel rules, queue or player integration.
