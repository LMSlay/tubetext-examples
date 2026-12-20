# Check podcast timestamp drift around ad breaks

A transcript can contain the right words and still point to the wrong moment in a different download. [Apple Podcasts](https://podcasters.apple.com/support/5316-transcripts-on-apple-podcasts) says it may omit the transcript segments whose audio was dynamically replaced. An omitted segment is not evidence that nothing was spoken there.

## Check the listening copy before exporting quotes

1. Record which permitted audio edition the timestamps came from and which edition the reader will open. Keep the episode link, edition label, duration and retrieval time. Don't use episode title alone.
2. Pick short, unmistakable spoken phrases immediately before and after each suspected insertion. Listen for them in the destination copy; don't anchor on generic phrases or the ads themselves.
3. Compare the timing difference between the two copies at each anchor. A matching beginning does not validate the rest of the episode. If the offset changes, do not shift every cue by the same amount.
4. Verify the quoted sentence and its start time in the destination copy. If you cannot access that copy, label the timestamp as belonging to the source copy or leave it out.

### Fictional example

| Spoken anchor | Source audio | Destination audio | Difference |
| --- | --- | --- | --- |
| Host frames the interview | 02:10 | 02:10 | 0 s |
| Guest names the first study | 09:40 | 10:10 | +30 s |
| Guest gives the closing recommendation | 24:10 | 25:25 | +75 s |

The first match would let a bad file pass. A blanket +30-second shift would land the last quote 45 seconds early. Check the quote itself instead.

If you need fresh timestamps for a permitted public RSS or Apple Podcasts episode, [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) documents generated timestamps and subtitle outputs from the audio it processes. This is not Apple or publisher transcript export; it does not confirm which variant everybody receives. Check an existing publisher transcript first if it meets your needs. The table is a static illustration; no media, Actor or AI run was used.
