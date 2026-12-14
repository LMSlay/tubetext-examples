# Verify chapter markers in the delivery player

A chapter file can be present without producing visible markers or usable navigation. Check what the delivery player actually does at the corresponding time in the content.

[Fluid Player issue #983](https://github.com/fluid-player/fluid-player/issues/983) requests progress-bar chapters and chapter events. The related [draft change](https://github.com/fluid-player/fluid-player/pull/984) includes cases such as linear ads, a suggested-video change, and hover without navigation. A proposal is not proof of released support. The [HTML standard](https://html.spec.whatwg.org/multipage/media.html#the-track-element) identifies chapter titles as a track purpose distinct from captions; confirm how your player and delivery setup expose it.

## Check visibility, navigation, and tracking separately

1. Keep a reviewed chapter list tied to the exact video cut. Pick a point just before a boundary, the boundary itself, a real gap if the list has one, and a chapter near the end. Write down the expected title and content timestamp at each point.
2. Open the authorized delivery player. Check markers or the chapter menu, then select a chapter and wait for playback to settle. Confirm the **actual content position and visible scene** against the edited video. A highlight or hover tooltip is not proof that playback moved.
3. If the player runs linear ads, separate ad time and content time. Check what happens just before and after an ad. Don't count a hover, an ad progress tick, a chapter refresh, or a resume that stays in the same chapter as a new navigation. Check that switching videos clears old markers and that a late response from the earlier video does not restore them.
4. If you record analytics, distinguish markers displayed, chapter selected, and verified navigation completed. A UI callback alone does not prove successful navigation. Keep the status unknown when you cannot observe the actual destination.

| Observation | Next check |
| --- | --- |
| Chapter title displays, but the scene does not change | Verify the runtime seek and the actual content clock. |
| A marker points to the wrong cut | Rebind to the approved version; do not shift all chapters by guesswork. |
| The older video's chapters reappear after switching | Check which video revision the late chapter response belongs to. |
| Captions work but chapters are absent | Check chapter support and configuration separately from captions. |

If a TubeText transcript or analysis helps you draft chapter labels, use the final video and the actual player to verify them. A suggested timestamp is not a confirmed chapter destination.
