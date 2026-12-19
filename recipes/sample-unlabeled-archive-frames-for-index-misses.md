# Check the video frames an archive index did not label

If you review only OCR hits, you can find bad labels but not missed slates, captions or title cards. Draw a sample from the frames that received no label, without mixing them with frames the indexer never saw.

1. Freeze the asset ID, exact proxy/cut and sampled frame timestamps. Export the universe of frames supplied to the indexer, not just its row output.
2. Separate frames with a positive label, frames evaluated with no label, and frames missing an evaluation receipt or marked failed. The last group is unknown coverage, not a negative.
3. Record a random seed and draw from the evaluated/no-label group. For a long collection, sample by collection or time band and record each band's denominator. Purposeful checks of suspicious sections belong in a separate list.
4. Have a reviewer mark readable text, title card, no relevant content or unable to judge. Save the timecode and evidence type for each correction. Keep guesses out of the archival description until approved.

**Synthetic example:** 90 of 100 sampled timestamps were evaluated; 60 of those 90 had no label. Of 12 randomly chosen unlabelled frames, 2 contain a missed slate, 9 have no relevant content and 1 is unreadable. Report those counts separately and identify the 10 unevaluated timestamps as a coverage gap. Don't call this 2% recall loss or a count of distinct missed slates; neighboring frames can show the same slate.

This is an offline review worksheet, not a claim about a scraper or model's accuracy. [GBH archivists' account of audiovisual cataloging](https://saadescription.wordpress.com/2026/04/21/outside-the-black-box-ai-shedding-light-for-av-cataloging/) describes using unlabelled samples for human inspection.
