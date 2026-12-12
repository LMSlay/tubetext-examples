# Verify Vimeo caption placement before ordering rework

If captions are readable and in sync, but cover a name, price, or chart in the published Vimeo embed, start by checking the destination player. A correct transcript and an accepted upload don't prove the player places captions where you intended.

[Vimeo's upload instructions](https://help.vimeo.com/hc/en-us/articles/21956884955537-How-to-add-captions-or-subtitles-to-my-video) accept both SRT and WebVTT. [3Play's Vimeo ordering instructions](https://support.3playmedia.com/hc/en-us/articles/227732088-Vimeo-Ordering-Captions-From-Your-3Play-Account) advise against ordering vertical placement for this integration because of how Vimeo displays captions. That is not a claim about every Vimeo product, player, or app. [One open player.js report](https://github.com/vimeo/player.js/issues/1133) describes captions disappearing in portrait when entering fullscreen programmatically but not with the built-in control; it is a reporter's environment, not a reproduced bug here.

## Test the actual destination

1. Write down the video revision, intended language and exact caption file. Confirm timing, words, and important nonspeech cues at the start, middle, and end. Keep an untouched approved copy.
2. Open the actual page with the permissions of its intended audience. Enable the selected track. At the same timecode, watch the actual embed in desktop and phone layouts. Check both normal and fullscreen playback where available, including the built-in fullscreen button and any custom one that viewers actually use.
3. Replay frames with important lower thirds, charts, and labels. Check larger viewer caption settings where supported. A subtitle file preview, upload confirmation, or appearance setting is not a placement test.
4. If the captions disappear only in one playback mode, investigate that delivery path without replacing the source file. If the words and timing are correct but captions overlap critical artwork, move the artwork on a controlled cut or use a delivery player whose placement you have actually verified. Preserve selectable captions. Review the rendered frame and check audio timing again after any edit.
5. If the captions themselves have errors, fix those errors or align an approved transcript to the correct cut first. Request a new speech-to-text draft only when the existing speech text is missing or not usable. [TubeText Any Video](https://apify.com/tubetext/any-video-podcast-transcript/input-schema) can produce draft SRT for a supported recording you have permission to submit; it does not fix player position or publish into Vimeo.

| Fictional result | Action |
| --- | --- |
| Correct captions; phone viewer's larger font covers a price | Adjust the artwork; retest the actual embed with the larger font. |
| CC disappears only in custom fullscreen | Check that control and built-in fullscreen separately; do not pay to retranscribe the video. |
| Caption file belongs to a shorter cut | Recover the correct file, or realign to this revision before checking placement. |
| Speech is intelligible but meaningful sound cues are missing | Fix caption content separately from positioning. |

[WCAG's prerecorded caption guidance](https://www.w3.org/WAI/WCAG22/Understanding/captions-prerecorded.html) explains why speech and relevant nonspeech information belong in captions. Don't delete an accurate caption track to make graphics look cleaner. This walkthrough uses hypothetical examples; it is not a test of your Vimeo page or an accessibility certification.
