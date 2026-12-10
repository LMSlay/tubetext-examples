# Check whether Microsoft 365 search finds a video by its caption text

Finding a phrase inside an open video tells you the player can search the transcript. To test whether someone can discover the video without already having its link, run a separate Microsoft 365 search.

1. Choose an existing test video in OneDrive for Business or SharePoint that you can view and edit. In the player, open **Video settings → Transcripts and captions**, choose the caption language and attach a WebVTT file. Use a distinctive phrase present in the captions and absent from the video title, filename and description.
2. Open the video and verify that its transcript contains the phrase. Then search Microsoft 365 for the same phrase as a viewer who already has permission to see the video. A title-only result or a match inside the open transcript does not verify that Microsoft 365 search found the video by the new caption text.
3. If organization search misses it, record that result separately from playback. Confirm the file was attached to the correct video, the viewer can open that video, and the search scope includes it. Do not make the video public to fix a test.

**Static example:** “Amber quartz onboarding” appears only in a caption at 00:35. Jumping to 00:35 from the transcript proves the player found the words. Seeing the video in Microsoft 365 search for those words answers the discovery question. Neither observation proves public web indexing.

[Microsoft's transcript and captions help](https://support.microsoft.com/en-us/clipchamp/stream-pages/view-edit-and-manage-video-transcripts-and-captions) explains the separate search paths and the viewing-permission requirement. This walkthrough is an example; it does not claim a live SharePoint test.
