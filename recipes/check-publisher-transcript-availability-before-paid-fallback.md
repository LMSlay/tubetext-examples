# Check publisher transcript availability before paying to transcribe a podcast

A player that hasn't checked the publisher, or failed to reach it, cannot say an episode has no transcript. Keep the **last successful publisher check** separate from the **last retrieval attempt** and from any copy you already have.

1. Match the exact episode and revision in the authorized feed. On a successful refresh, look for compatible [Podcast Namespace transcript entries](https://podcasting2.org/docs/podcast-namespace/tags/transcript), selecting by language and format, then check that the advertised file is usable. Plain text is useful for reading, but doesn't replace timed captions for seeking unless timings are actually present. No supported track in this feed snapshot doesn't rule out a transcript on the publisher's episode page or in another format.
2. Keep a saved copy readable offline, labeled with its source and last checked date. Show a failed or stale refresh beside it, not instead of it. Don't fetch during offline mode. A conditional HTTP [304 response](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.4.5) validates the matching cached representation; it isn't an empty response that wipes your feed metadata. A 404 for one transcript URL doesn't establish that other tracks don't exist.
3. Only consider a new paid transcript after checking available publisher sources for the required format, marking the unresolved gap, and obtaining authorization for the audio and spend. Review the estimate and set a spend limit where supported. An unperformed check, timeout, or broken link should not trigger a paid job automatically.

| Fictional state | What to show | Start a paid job automatically? |
| --- | --- | --- |
| Offline before the first refresh, no saved text | Availability unknown | No |
| Refresh completed, no compatible track in this episode | No supported track in the checked feed | No |
| Compatible track, but the URL times out or returns 404 | Advertised track not retrievable | No |
| Refresh failed, previously saved transcript exists | Read saved copy; last refresh failed | No |
| 304 against matching feed data with a transcript entry | Reuse the verified cached feed entry; check the transcript separately | No |
| Working plain-text transcript, task needs timed seeking | Readable text; compatible timings not verified | No |

[better-podcasts #111](https://github.com/johnymontana/better-podcasts/issues/111) shows why the distinction matters. [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) is an optional path for supported podcast sources after that decision, not a way to detect what is already cached in a player. This is a synthetic state example; no podcast was downloaded and no Actor was run.
