# Check whether a podcast transcript is readable outside its player

Your episode’s WebVTT can work for synchronized playback while someone opening the episode page without JavaScript only sees the show notes. Check those two paths before paying to transcribe the episode again.

1. **Verify the timed file.** Open the public VTT URL or the transcript in the player. Pick an unusual phrase in your own episode and play from its cue. Confirm the words and timestamp match the audio you released. [Podlove documents WebVTT as an episode transcript asset](https://docs.podlove.org/podlove-publisher/modules/transcripts/).
2. **Verify the reading copy.** Open the public episode page with JavaScript disabled and use Find to locate the phrase. If it is absent, inspect the initial HTML: a match inside a script or player configuration is not a readable paragraph. A clearly labeled link to a separate public transcript page can also work; follow it and repeat the check there.
3. **Reuse the reviewed text.** If you publish the transcript as page text, use headings, readable paragraphs and speaker labels; retain meaningful non-speech information. Keep the VTT for timed playback. If you show timestamps, distinguish episode time from a link that actually seeks. Confirm that the reading copy and the player track reflect the same approved revision.

**Fictional check:** “Turn the dial clockwise” appears in the player data at 00:42 but not on the script-free page. The recording and VTT are already correct. Publishing the existing line as readable text below the show notes fixes that gap; a fresh speech-to-text run would not.

See [W3C’s transcript guidance](https://www.w3.org/WAI/media/av/transcripts/) and [Google’s JavaScript SEO guide](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics). Script-free readability helps readers and fetchers that don’t run JavaScript. It does not verify search indexing or ranking. The example is synthetic; no podcast site was changed.
