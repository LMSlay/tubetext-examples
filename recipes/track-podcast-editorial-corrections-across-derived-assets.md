# Track podcast editorial corrections across captions, clips and search results

Correcting a transcript once does not necessarily correct the quote card, subtitle file, newsletter or answer generated from the old text. A podcast producer or research editor needs to know exactly which derived assets depend on the affected passage, and which destinations have actually been corrected.

There are public examples of this distinction. In October 2026, [YouSaid's correction log](https://yousaid.ai/corrections) described an ASR error that reached a share card and two videos. It also reported a separate attribution error reaching a cached quote and a rebuild that accidentally restored previously withdrawn pages. In November 2026, [FERN's log](https://fern.news/corrections/) described changing a transcript, captions and editorial text while the original audio stayed unchanged. These are publisher reports, not independently reproduced tests. [AP's editorial principles](https://www.ap.org/about/news-values-and-principles/telling-the-story/) also distinguish correcting material and notifying recipients that used it.

## Separate the source from the editorial decision

For audio and text that you own or are authorized to process, record:

- The episode and exact audio revision, the transcript revision, the source segment ID and its time range, and how the speaker's identity was established.
- A correction ID, affected passage or entire episode, reason, decision (hold, correct, withdraw), effective time, editor approval, and a link to any public correction notice. Keep this decision apart from automatically rebuilt indexes.
- Each derived asset ID, source dependencies (including material that has been paraphrased), exact revision, intended destination, and verification state. If the dependencies are unknown, hold the item for review instead of assuming it is unaffected.
- When and where correction or withdrawal was requested, whether it was acknowledged and what was actually observed afterwards. Do not say an already-downloaded copy, sent email or third-party cache has disappeared merely because the publisher updated a page.

Do not silently change a verbatim quote to what the speaker should have said. Distinguish (a) a transcription mistake while audio is unchanged, (b) a revised recording, and (c) a factual editorial correction separate from the original words. Label editorial summaries and translations separately from literal excerpts.

## A fictional correction ledger

Assume segment S1 from transcript T1 is placed on hold after a factual transcription error. A human checks the authorized recording and approves T2 for that segment. Segment S2 is separately verified. No real episode or quotation is used in this example.

| Artifact | Dependency | Current state | Serve as current? |
| --- | --- | --- | --- |
| Original captions | S1/T1 | Replacement pending | No |
| Episode summary | S1/T1 | Review pending | No |
| Search embedding | S1/T1 | Reindex pending | No |
| Previously mailed newsletter | S1/T1 | Correction notice sent; old copy may remain | No |
| Unaffected subtitle | S2/T1 | Verified current | Yes |
| Corrected caption | S1/T2 | Verified current | Yes |
| Quote card without source lineage | Unknown | Review needed | No |

An item can become eligible only when the exact dependency is known, its revision is approved for the intended use, no effective hold or withdrawal applies, and the output has been verified. If an asset uses multiple passages, all must pass. A cache hit or an index rebuild must consult the authoritative correction decisions, not reset them. For an owned search system, retire affected text and vectors from retrieval and verify independent search/read paths. For destinations you cannot control, record the limited action and its observed result rather than claiming a universal purge.

Keep only authorized audit information under your retention rules. A rights or privacy withdrawal may require deletion of the underlying words, media and derived data; an audit identifier and permitted metadata can record the disposition without reproducing prohibited content.

## Where transcription fits

[TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/input-schema) accepts RSS, single-episode links and authorized direct audio URLs; timestamped text is on by default, and optional segments, SRT, VTT and chunks support downstream review. Reuse a suitable authorized publisher transcript first. If a corrected recording needs new text, select the intended revision rather than trusting the feed's only-new-episodes option (which remembers episode links). Check the returned item and the affected passage against that precise recording.

The [public output schema](https://apify.com/tubetext/podcast-transcript/output-schema) provides transcript and episode metadata, but does not promise a correction ledger, verified speaker identity, audio fingerprint, downstream asset discovery, or automated revocation. Speaker labels are estimates. The ledger above is a separate editorial workflow, not a feature claim or a live Actor run. Review [current pricing](https://apify.com/tubetext/podcast-transcript/pricing) before submitting work; applicable start and transcription events are separate.

Static fictional example only. No live media, publisher account, correction or product run was changed.
