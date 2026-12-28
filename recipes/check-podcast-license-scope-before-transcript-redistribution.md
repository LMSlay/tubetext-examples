# Check podcast license scope before transcript redistribution

A publicly available RSS feed identifies content you can discover. It is not, by itself, permission to republish an episode, its transcript, a translation, or a derived dataset.

## Inventory rights separately from discovery

The [Podcast Namespace license tag](https://podcasting2.org/docs/podcast-namespace/tags/license) describes licensing of the audio or video at the channel or episode level. A known license uses the namespace's defined identifier; a custom license also needs a link to its terms. The [companion explanation](https://podcasting2.org/docs/podcast-namespace/examples/license/license) distinguishes availability from permissions for reuse. Do not infer the transcript's independent licensing solely from the presence of an audio/video tag. Record the actual source and scope of the terms, and resolve inconsistent or ambiguous declarations with the rightsholder.

[Creative Commons' license overview](https://creativecommons.org/cc-licenses/) explains that different licenses restrict commercial use, distribution of adaptations, or require compatible licensing of shared adaptations. Which activities actually require permission depends on the rights involved and applicable law. A license does not establish that third-party elements are cleared; see the [Creative Commons FAQ](https://creativecommons.org/faq/). Check the actual terms, scope, planned use and any separate permission.

## Example review queue

Fictional entries; the proposed operation is **commercial redistribution of a newly generated transcript and translated version**. The labels below are review states, not legal determinations.

| Episode | Audio/video declaration | Independent transcript or other evidence | Queue decision |
| --- | --- | --- | --- |
| A | channel uses CC BY 4.0 | published transcript marked separately with restrictive terms | resolve transcript scope, derivative rights and attribution |
| B | channel CC BY 4.0; item CC BY-NC 4.0 | no separate grant | flag commercial-use restriction and resolve item scope |
| C | item custom license, missing terms URL | no other grant | missing terms; don't assume permission |
| D | no explicit tag | no other permission evidence | unknown; don't assume public-domain status |
| E | item CC BY-ND 4.0 | planned translated edition | review adaptation restriction before sharing |
| F | own episode | written authorization covers recording, transcript, translation, commercial distribution; no uncleared third-party media in this fictional case | scope documented; keep evidence and required notices |

Of these six rows, only F has documented permission for the stated use in the example. Five need further rights review; a missing tag is not evidence that use is forbidden in every circumstance, nor that it is permitted. Do not infer permission from an HTTP 200 response, file extension or a successful speech-recognition output.

For each row retain feed identity, episode GUID and version, tag location, exact terms URL, observation time, intended use, rights evidence and review decision. Keep discovery records separate from authorization to process or publish. Check the audio/video license, any separately licensed published transcript, third-party clips/music, translations and contractual restrictions. Seek qualified advice for ambiguous real cases.

## Fit with public transcript tools

[TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/input-schema) documents RSS feeds, Apple Podcasts links and direct audio inputs; the [output](https://apify.com/tubetext/podcast-transcript/output-schema) describes text, timestamps, optional SRT and RAG chunks. This can be used with content you have the right to process, but its publicly documented output is not a rights-clearance receipt. A downstream review ledger can be maintained independently of the transcript tool. This guide uses fictional metadata only; no protected podcast audio or text was downloaded, transcribed, republished or processed in a paid run.
