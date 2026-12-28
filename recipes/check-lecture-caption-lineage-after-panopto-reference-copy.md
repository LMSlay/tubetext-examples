# Check lecture-caption lineage after a Panopto course copy

A course team copies the same lecture into next term's course folder. The caption audit then lists two lecture URLs, and another instructor fixes a spelling error independently. Should the team generate captions three times, revise the original recording, or inspect which copy has actually changed?

This is a static illustration with fictional video keys and revisions. It is not an integration with Panopto, a student record, or a live accessibility audit.

## 1. Establish whether the course copy still refers to a source

Panopto's [December 2023 release notes](https://community.panopto.com/discussion/2178/panopto-13-on-premises-release-notes-december-2023) describe reference copies, which use the source video's media, captions and timeline content while allowing distinct settings and access controls. They are not equivalent to full, independent copies. The [University of Oregon's course-copy guidance](https://teaching.uoregon.edu/resources/copying-panopto-videos) explains that source edits propagate to references, whereas editing a reference can make it a standalone copy. The institution also advises checking embedded videos after moving them into a new course.

Before spending on a new transcript, confirm which content is linked in the institution's actual version and settings. Use authorized video-library metadata or ask the responsible owner; do not treat an identical title, filename, duration or source-course URL as proof. A reference can have a different viewer permissions context. Do not read or transfer restricted source content solely because a copy is visible elsewhere.

## 2. Keep placements, content lineage and caption revisions in separate columns

A synthetic record of one authorized content lineage:

| Course placement | At initial observation | Caption revision | Next observation after supported, approved edits |
| --- | --- | --- | --- |
| Original lecture A | Source A | A-c1 | A-c2 |
| Course copy B | Verified reference to A | A-c1 via A | A-c2 via A, still linked |
| Course copy C | Verified reference to A | A-c1 via A | Independent C-c1 after unlink/edit |
| Course copy D | Current ancestry unavailable | Unknown | Unknown; do not assume linked |

At the initial observation there are four placement records, three with known lineage, but one known caption revision across A/B/C. At the later observation, A and B share A-c2; C needs to be checked as its own caption revision. The unresolved D row is not silently merged.

The numbers count known distinct caption revisions in this fictional inventory; they are neither a count of captioned classes nor evidence of learner access. Even if C's underlying audio was not changed, a locally changed subtitle can differ from the original. If only the media fingerprint matches, the caption rendition and editorial approval are still unknown.

## 3. Check scope before editing or ordering captions

- If correcting the linked original would affect multiple courses, obtain the responsible owner's approval first and verify what remains linked. The University of Oregon cautions against editing earlier course recordings indiscriminately, including privacy concerns.
- If a new term needs a different edit, consult your institution's supported copy/unlink workflow so that past courses aren't unintentionally changed. Verify the resulting media/caption revision and actual playback in the new course. Do not make a full copy by opening a live editor simply to inspect lineage.
- If the source already has valid captions for the required language and edition, evaluate the existing authorized file before ordering new recognition. Check its timing and content in the actual course placement.
- If the caption revision changes, revalidate any derived transcript or search index associated with the older revision. Check whether media, timebase, caption text, locale or access scope changed; a changed caption alone might require editorial reconciliation, not new speech recognition.
- If source state or intended access cannot be verified, keep that placement unresolved. Do not publish or broaden its permissions to make a transcription tool work.

For each authorized placement keep the course/video key, current copy status and observed source reference, evidence time, media hash or version when available, exact caption version/language, provenance and editorial status. Track viewer accessibility checks individually; a valid reused caption asset does not prove every embedded player can display it. Do not merge learner-specific notes, quiz results or usage statistics merely because two placements share the same lecture.

## 4. Where TubeText fits

If a new speech transcript is actually needed and your institution permits this processing, [TubeText Podcast Transcript & Video to Text](https://apify.com/tubetext/any-video-podcast-transcript/input-schema) accepts supported direct audio/video file links and documents text and subtitle outputs. Use only media you are authorized to process, through an approved source and data-handling method. Do not make private lecture recordings public. For supported authorized YouTube material, [YouTube Transcript & Subtitles](https://apify.com/tubetext/youtube-transcript-fast/output-schema) exposes transcript source, language, text and optional SRT; these are not Panopto reference metadata, native captions verification or the student's permission record.

The actor does not establish course-sharing rights, Panopto source ancestry, caption inheritance, unlink state, compliance, or accessibility in the destination player. Use the institution's native tools for those checks. Prefer retaining the authoritative existing captions if valid.

Sources: [Panopto 13 release notes](https://community.panopto.com/discussion/2178/panopto-13-on-premises-release-notes-december-2023), [University of Oregon course-copy guide](https://teaching.uoregon.edu/resources/copying-panopto-videos), [TubeText supported input](https://apify.com/tubetext/any-video-podcast-transcript/input-schema), [YouTube output contract](https://apify.com/tubetext/youtube-transcript-fast/output-schema). Checked December 28, 2026. No private course data, actual video processing or live course changes were used.
