# Export a newly added YouTube subtitle language without redoing the whole channel

A creator exported English captions on Monday, then published Spanish captions on the same videos on Thursday. A job that skips previously delivered videos is useful for watching **new uploads**. It should not be used to prove that last week's videos have no new subtitle tracks.

[YouTube Studio](https://support.google.com/youtube/answer/2734796) lets an owner add a language on an existing video. [TubeText's input schema](https://apify.com/tubetext/youtube-transcript-fast/input-schema) describes `skipAlreadyScraped` as remembering delivered videos. The public docs do not promise a separate skip history for each requested language.

## Keep the update separate from the monitor

1. Leave the weekly channel monitor alone. Find the exact video IDs where the owner added Spanish or where a track change is expected. If the channel is yours, download the new track from Studio when that already meets the need.
2. If you need an API export, use a fresh, narrowly scoped job with just those video URLs: `skipAlreadyScraped: false`, `languages: ["es"]`, `includeSrt: true`, and `aiFallback: false` when you only want existing captions. Do not clear your monitor's history.
3. Check the returned language and time-aligned text before marking Spanish complete. The schema says the original auto-generated track may be returned if none of the preferred languages are available. A returned English track is not a Spanish export; a missing result is not proof the owner never published a track. Keep the previous English export either way.
4. Save per video, returned language and export date or track revision. If a newly downloaded track is for a different cut, check timing against that cut before publishing it.

**Fictional example:** three targeted IDs yield two Spanish tracks and one English fallback. Deliver two Spanish SRT files and leave the third Spanish item unresolved. The English fallback, if billed, still counts as a transcript charge. At the [published Free-plan rates](https://apify.com/tubetext/youtube-transcript-fast/pricing), three billed primary transcript events and one applicable start would be $0.00755 before credits (AI off). That is a pricing illustration, not an observed bill, a live Actor result or a guarantee of language coverage.
