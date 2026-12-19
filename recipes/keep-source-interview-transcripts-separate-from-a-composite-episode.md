# Keep full interview transcripts separate from a composite episode

A podcast can publish a new edited episode that points readers to the full transcripts of earlier interviews. Those links are useful references, but copying their text or timestamps into the new episode record makes it look as though every line was aired again.

[Tim Ferriss episode 740](https://tim.blog/2024/05/24/greg-mckeown-and-diana-chapman/) links to separate full transcripts for the two original conversations. Store each original interview as a source, not as a verified transcript of the composite cut. The show's [transcript index](https://tim.blog/2018/09/20/all-transcripts-from-the-tim-ferriss-show/) is a discovery page, not each episode's publication timestamp.

1. **Identify the target recording.** Keep the feed/item identity, publisher date with timezone when known, and selected audio URL. Record the current recording version or a fingerprint if you have a stable way to compute one. Keep fetch time separate.
2. **Classify each text reference.** Use labels such as `exact_cut`, `source_interview`, `excerpt`, and `unknown_scope`. A link from a show note establishes association, not exact coverage. A changed text link can be an editorial correction, not a new episode. [Apple documents replacing a transcript in RSS](https://podcasters.apple.com/support/5316-transcripts-on-apple-podcasts).
3. **Keep clocks local to the recording.** For quotations or timestamped navigation, use the target cut and verify anchors against that audio. If you start with [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript), verify which episode and audio the result represents before using any time offsets. If the exact cut is not verified, label timestamps as belonging to the source interview or leave target times blank.
4. **Expose gaps instead of filling them by inference.** Never concatenate full source transcripts and label the result the composite transcript. For search, index related texts with the recording scope shown alongside results.

| Static example | Archive result |
| --- | --- |
| A composite links two full interviews | One target recording; two source references; target transcript not verified |
| A quote exists in an original interview but is absent from the composite | Search result must point to the original recording |
| A quote moves from 40:00 in the source to 5:10 in the composite | Keep separate clocks; use 5:10 only after verifying the target |
| Publisher updates the exact-cut transcript URL, same audio and episode | New text revision, not a new publication |
| A transcript link has no verifiable recording scope | Label unknown; no target timecodes |

These examples are static, not an Actor run or a guarantee of publisher transcript availability.
