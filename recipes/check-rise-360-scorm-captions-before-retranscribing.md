# Rise 360 captions work in the editor but not in the LMS

Check whether a learner receives the right WebVTT track before buying another transcription. In this [public SCORM 1.2 support case](https://community.articulate.com/discussions/discuss/ai-generated-closed-captions-not-working-in-rise/1262170), the author could see captions in Rise, while the LMS reported a 404. Support advised checking the published package first. The thread does not confirm a resolution.

## Start with the version your learners actually use

1. Note the course revision, video block or embed, video cut, language, package type, and exact LMS deployment. Confirm the deployed course is current using approved learner access. A file preview on your own computer is not the deployed course.
2. For a **standard** SCORM package with a native Rise video, open the exact exported ZIP locally. Check `scormcontent/assets` for the caption sidecar. Confirm the expected name, language, WebVTT format and beginning/middle/end cues. Keep a copy of already approved captions before re-exporting.
3. If the file exists, check the actual learner playback. An authorized administrator can inspect the request for that track: 404 suggests a missing file or wrong path; 403 points toward an access or delivery issue; a 200 containing a login page is not a successful caption response. Check that the payload is WebVTT, the server serves it as `text/vtt`, and the caption toggle selects that track. Do not widen learner permissions to make a test pass.
4. For a [Connected Package](https://www.articulatesupport.com/article/Rise-360-Deploying-Content-with-Connected-Packages), content is hosted by Articulate; a missing local VTT in the launch ZIP is not the same diagnosis. Check the version and hosted track actually delivered to an authorized learner. For a third-party embedded video, check the host's caption track before treating it as a Rise asset.
5. If the **approved file** is missing from the deployed package but exists in your records, reattach it to the correct video and language, then re-export or update under the applicable deployment workflow. Only if acceptable captions are genuinely absent and you have permission to process the recording, [TubeText Any Video](https://apify.com/tubetext/any-video-podcast-transcript/input-schema) can produce draft VTT for a supported source with `includeVtt: true`. It does not publish SCORM or fix the LMS. Review the draft against the recording, including meaningful sound cues, before treating it as final.

| Fictional observation | Next check |
| --- | --- |
| A standard ZIP contains English VTT but learners see 404 | Compare the requested asset path with the actual deployed package and check whether learners received the right revision. |
| A caption request returns 200 and an HTML sign-in screen | Check authorized learner delivery with the LMS administrator. Retranscribing does not fix this. |
| Learners get a valid French VTT on an English track | Fix the track association and verify on the exact rendered video. |
| The Connected Package launch ZIP has no VTT | Test the hosted course and its actual selected track before concluding it is missing. |

[Rise's native video instructions](https://www.articulatesupport.com/article/Rise-360-How-to-Add-Closed-Captioning-to-a-Video) describe VTT upload and language selection. The examples above are fictional troubleshooting cases, not a test of a real learner account. Use synthetic material if you need a separate sandbox; don't upload a private course to a third-party test service without authorization.
