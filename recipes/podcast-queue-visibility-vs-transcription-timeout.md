# Check queue visibility before retrying a long podcast transcript

Two workers may start the same episode even though the first one has not timed out. If you use an Amazon SQS standard queue, look at when the message becomes visible again separately from your worker’s timeout and the transcription provider’s status.

## Read the three clocks

| Event in a synthetic run | Minute |
| --- | ---: |
| Worker A receives the message | 0 |
| Queue visibility ends unless extended | 15 |
| Worker A’s transcription finishes | 17 |
| Worker A’s own deadline | 20 |

At minute 15 the message can be picked up again. That does not prove the first run failed. In this example worker A is still working and finishes at minute 17. If A extends visibility at minute 12 with a timeout of 10 minutes, that new visibility window ends at minute 22. This removes that particular gap, but [SQS standard queues can still deliver a copy more than once](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues-at-least-once-delivery.html).

## Check for an existing result before starting another run

1. Keep one stable job key for the intended episode/audio revision, transcript language, and output options. Do not use a new delivery’s receipt handle as the job key.
2. On a second delivery, check a durable job record. If it points to a completed export, reuse the result. If it points to an in-flight provider run, reconcile that run rather than immediately launching another one. If the starting request timed out and its result is unknown, do not assume no run was created.
3. Persist the transcript result before deleting the queue message. If a worker can lose its claim, ensure a late result cannot overwrite a newer accepted result. A read-then-write check on its own is not enough when two workers start together.

See [AWS’s visibility-timeout guidance](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html) for visibility changes and heartbeat limits. This example does not require changing a queue or launching a request. If your queue submits to [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript), keep any returned run ID with the job. This synthetic example does not test the Actor or promise that duplicate submissions are free.
