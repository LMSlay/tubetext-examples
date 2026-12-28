# Separate YouTube's AI label from visual and audio verification

When preparing a creative brief or fact-checking a quote, a transcript can tell you what was said in a video. It cannot prove that the apparent speaker actually recorded those words.

## Check three different kinds of evidence

- **Viewer disclosure:** Look for the platform's AI disclosure on the player or in its expanded description. [YouTube's disclosure guidance](https://support.google.com/youtube/answer/14328491?hl=en) describes realistic, material alterations that require disclosure and minor or non-realistic changes that may not.
- **Technical provenance:** [YouTube's verification tool](https://support.google.com/youtube/answer/18925258?hl=en) checks Google SynthID and supported C2PA Content Credentials. Use [the verifier](https://youtube.com/verify-ai) in a signed-in web browser for a public video you are allowed to review. It also accepts unlisted links; don't submit someone else's confidential link without authorization. It does not support an in-progress livestream, private video or local-file upload. A negative result is not proof that a video is authentic.
- **Content evidence:** Keep the relevant time range, the transcribed words, the observed visuals and the original video link. Do not infer identity, endorsement, consent or real-world truth from the words alone.

If the verifier detects a watermark, it can report audio and visuals separately and indicate intervals where detection is inconclusive. Supported Content Credentials can provide additional provenance information; inspect the actual stated actions rather than treating every credential as proof of generation.

## Example ledger (fictional; not a detector test)

The visual and audio columns below are SynthID interval observations, not C2PA verdicts. Record any Content Credentials separately.

| Asset | Visible disclosure | Visual signal | Audio signal | Safe finding |
| --- | --- | --- | --- | --- |
| A | yes | detected | not detected | disclosure observed; visual signal detected; audio origin unknown |
| B | not seen | not detected | detected | audio signal detected despite no observed label; visual origin unknown |
| C | not seen | not detected | not detected | no supported watermark found in this check; authenticity unconfirmed |
| D | yes | unknown | unknown | disclosure observed; technical result inconclusive |
| E | not seen | not checked | not checked | not verified |

All five rows require separate source corroboration for a claim that a real person made an endorsement. Keep the time and type of each supported signal, and record missing or inconclusive checks without filling them from an AI-generated summary. A detected signal in one interval doesn't establish the provenance of all other intervals.

## How to use with existing video research

[TubeText Video Breakdown AI](https://apify.com/tubetext/video-breakdown-ai/output-schema) documents structural outputs for the opening hook, shots, on-screen text, spoken script and pacing. Use them to locate moments worth checking in the video, not as a substitute for verification. The published schema does not document a SynthID or C2PA validation field, identity verification, or endorsement authentication. Use the official source for provenance checks and maintain a separate evidence ledger. This static guide did not run the Actor or submit a video for verification.
