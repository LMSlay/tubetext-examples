# Spotify chapter titles vs. chapter hooks

If the words on a Spotify discovery card differ from your episode's chapter title, first identify which surface you're editing. Spotify can display a separately generated chapter hook; different listeners may see different wording. Changing the chapter title is not a way to edit the hook directly.

| What you want to fix | Where to look |
| --- | --- |
| A chapter starts on the wrong word | Check the timestamp against the exact released episode, then correct the chapter in the creator dashboard or in the manual chapter source. |
| A chapter has the wrong title | Edit the actual chapter. Valid manual chapters in the episode description replace automatic chapters. |
| A Spotify discovery hook overstates what the episode says | Hooks are not editable. If the wording is unsuitable, Spotify documents a separate switch for hooks, at the episode or show level. |

## Dry run: check the released audio and the right surface

Imagine a transcript identifies a guest's example at 03:42. On the released audio, a short sponsor segment means the same example actually starts at 04:12. The chapter start should be **04:12**. If a discovery hook calls the example a guarantee but the audio says it is only an estimate, fixing the start time won't fix that wording. Review the chapter title and the hook separately; the hook can be turned off without treating it as an editable title.

For manual description chapters, use at least three in time order, one plain-text line each, starting at `00:00`. For automatic-chapter editing, Spotify documents at least 30 seconds between starts and at least three chapters; edit on the web, not in the creator mobile app.

[TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) can supply timestamped text for supported episodes as a drafting input. It does not publish Spotify chapters or control Spotify's hooks. This example uses invented times and wording; no account, episode, or Actor was run.

Source: [Spotify for Creators: Episode chapters](https://support.spotify.com/pw/creators/article/episode-chapters/).
