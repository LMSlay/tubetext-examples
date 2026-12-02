# A podcast RSS import lock is not a missing transcript

If you're moving a show you own and the new host rejects its RSS feed as locked, resolve the import restriction at the old host. Don't regenerate an episode transcript to fix a feed-level error.

[Podcasting 2.0](https://podcasting2.org/docs/podcast-namespace/tags/locked) defines a channel-level `<podcast:locked>` tag. A value of `yes` tells other hosts to reject imports. A value of `no` doesn't establish ownership; the new host may still verify it. For example, [Transistor's import checklist](https://support.transistor.fm/en/article/how-to-prepare-my-rss-feed-before-importing-to-transistor-6mlt98/) separately checks the lock and sends a verification email using the feed's iTunes address. Use the supported owner-verification route and avoid exposing a personal address when an approved business or managed address works.

## Keep these checks separate

| Symptom | Check | What the result does not establish |
| --- | --- | --- |
| New host says the podcast is locked | Check `podcast:locked` in the original RSS and ask the owner to use the old host's setting. | It doesn't tell you whether an episode has a transcript. |
| Import works but a particular transcript didn't carry over | Compare the episode's GUID, audio and optional [`podcast:transcript`](https://podcasting2.org/docs/podcast-namespace/tags/transcript) link; keep a local copy. | An audio import doesn't demonstrate that the timed transcript was copied. |
| Existing listeners are still on the old feed | Check the old host's redirect after verifying the new feed. | Successful import alone doesn't redirect subscriptions. |

**Fictional fixture:** a feed has `locked=yes` and episode A already has a valid VTT. Keep the VTT and handle the import lock separately. If episode B has no usable timed file and you own or are authorized to process its audio, [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) is a separate transcription option. It is not an ownership verifier, importer, or feed redirect.

Example only; no live feed, migration, or Actor run was used.