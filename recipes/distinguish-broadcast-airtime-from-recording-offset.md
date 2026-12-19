# Distinguish broadcast airtime from recording offset

A time such as 18:05 on a broadcast schedule is not a seek position. And a transcript at 05:00 in one recording may point to a different sentence in another. Store the clock with the quote rather than asking a reviewer to guess.

## Record two clocks

- **Airing:** station, date, local time with zone or UTC offset, and airing/cut identifier if known. Keep advertised airtime separate from an independently established recording start.
- **Source:** archive catalog ID and link, exact file or player version, audio role, and heard cue start/end as offsets from that source. Keep transcript candidate and reviewed audio evidence separate.

| Synthetic evidence | What to publish |
| --- | --- |
| Recording start is verified as 18:00 UTC. The cue plays at 00:05:12. | Cite that recording's 00:05:12; 18:05:12 UTC is a derived airtime only while the recording clock is continuous. |
| The source page shows a scheduled start of 18:00; actual capture start is unknown. | Cite the verified recording offset. Mark actual airtime unknown. |
| The rebroadcast inserts a 30-second intro; the line plays at 00:05:42. | Cite the rebroadcast at 00:05:42 or the original at 00:05:12. Do not pair one version's URL with the other version's offset. |
| The same file has the main track and an audio-description track, and the candidate words are heard only in the latter. | Identify the description track and speaker role. Do not attribute those words to the main programme. |
| Results include a machine-text hit but access to the original audio is unavailable. | Keep as a search lead. Do not label it as an audio-verified quote. |

Before sending a reference, open the exact source that the recipient can access and replay the cited cue. If the player offers no stable time link, give the catalog link plus the literal offset. If offsets drift, spot-check early and late before using a single correction throughout.

The [American Archive of Public Broadcasting workflow](https://blog.americanarchive.org/2020/06/05/how-to-fix-it-and-why-crowdsourcing-to-save-public-media/) illustrates transcript discovery and review against broadcasts. The [BBC archive dataset notes](https://github.com/bbc/dsrp_bbcavs10k_distribution/blob/main/README.md) illustrate why a broadcast capture can have multiple audio and subtitle tracks. Neither source implies third-party extraction rights.

If you have access to a supported public video and need a standalone text or subtitle export, see [TubeText Podcast & Video Transcript](https://apify.com/tubetext/any-video-podcast-transcript). The table is a synthetic editor checklist, not an Actor run or a claim that TubeText finds broadcast airtime, resolves archive rights, or selects a particular broadcast audio track.
