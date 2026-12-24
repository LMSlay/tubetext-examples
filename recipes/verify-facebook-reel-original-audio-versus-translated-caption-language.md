# Facebook Reels: why the spoken transcript and translated captions can have different languages

If a Facebook Reel plays in a language you did not expect, first identify which part changed: audio, generated caption, translated caption or the text that is part of the video image. A Spanish transcript and an Urdu caption on the same Reel need not be a contradiction. They may represent different layers.

This is a source-and-language verification checklist for creators, researchers and accessibility teams, not a Facebook setting repair or an audio translation service. Documentation checked 2026-12-24.

## Keep four layers distinct

| Layer | Example | Evidence to retain |
|---|---|---|
| Creator's original audio | Original Spanish narration | Authorized master/version and its source language |
| Playback audio | Creator-uploaded English dub or AI-translated English speech | Audio choice, translation label if shown, observation time, device/app |
| Player text | Automatic closed captions, possibly translated | Selected caption language, whether translated, text sampled from the same playback time |
| Embedded text | Text baked into the image; ads, subtitles or graphics | Frame or creator source at the same time, manually verified language |

The player's interface locale and caption preference are separate observations. Neither proves the audio's language. Speech recognition detects the sound it actually receives, not the creator's original-language metadata or the on-screen words.

[Meta's announcement](https://about.fb.com/news/2025/10/discover-reels-around-world-meta-ai-translation/) describes dubbed voice, optional lip synchronization and a translation control in the playback menu. Availability and language rollouts vary. It also [announced in August 2025](https://about.fb.com/ltam/news/2025/08/expandimos-las-traducciones-de-meta-ai-en-facebook-e-instagram/) that Page owners could upload up to 20 independently translated audio tracks per Reel and add, replace or remove them. A translated voice is not necessarily AI-generated. Similar-sounding voices, lifelike mouth movements and matching language codes do not establish origin.

## Real situations that demonstrate the distinction

- A [December 15 Facebook iOS report](https://www.reddit.com/r/facebook/comments/1ylsi3a/facebook_keeps_translating_video_and_reels/) describes manually switching caption text to Spanish, then seeing Urdu again after reopening. It does not establish a change to the spoken audio, or a confirmed fix.
- An [older translation-control discussion](https://www.reddit.com/r/facebook/comments/1qjjx2a/block_meta_translation_how_do_i_turn_off_fking/) contains mixed experiences with the original-audio selection; controls seen by one viewer are not guaranteed for all viewers.
- A [November discussion](https://www.reddit.com/r/facebook/comments/1xynu0q/) reports that the motion of the speaker's lips changes with the language choice. This is consistent with optional lip synchronization, not proof of any particular track's original language.
- [A creator's August report](https://www.reddit.com/r/facebook/comments/1veg5dv/) describes original embedded subtitles alongside incorrect automatically generated subtitles returning after being disabled. Another [accessibility discussion](https://www.reddit.com/r/deaf/comments/1xqjy79/facebook_captions_help/) concerns captions obscured by interface text. An external transcript may be useful for reading; it does not remove the original player's overlay.

These cases are reports, not controlled tests performed by TubeText.

## Safe verification workflow

1. For owned, authorized recordings, retain the original master and its exact version. When researching public media, record the canonical public URL and check authorization for any processing or reuse.
2. Record the actual playback session: observation time, app/browser and device, selected audio language, caption language, visible translation label and whether the words are burned into the image. If the UI offers a legitimate option for original playback, compare that option at the same timestamp. If the option is absent, mark it unknown; don't bypass restrictions.
3. For an authorized audio track, make a time-aligned speech transcript. Mark its detected spoken language separately from the language the viewer requested. Verify names, numbers and other important terms against the authorized source. Attach translated text or captions as a separate artifact. For pictures with burned-in text, manually check the image at the same timestamp.
4. Record what changed after the user's preference change or app restart. If caption text changed but the audio did not, send caption-specific evidence to support. If the selected track changed, keep separate records rather than overwriting the original transcript.
5. Never claim that a different detected language proves faulty speech recognition. If the actual track is unknown, report uncertainty.

## Worked examples (all synthetic)

Each row refers to a single hypothetical observation, not measured product behavior.

| Case | Known source | Observed audio | Visible caption | Correct label |
|---|---|---|---|---|
| A | Spanish master | Spanish | Urdu | Caption-language mismatch; audio may be correct |
| B | Spanish master | English selected, translation marked | English | Translated playback, not original Spanish |
| C | Spanish master | English creator-supplied track verified | English | Creator-uploaded dub, not assumed AI |
| D | Unknown master | English | English | Audio/caption match, origin unknown |
| E | Spanish master | Spanish | Spanish embedded; English player CC | Separate text layers |
| F | Unknown master | No speech | English text in picture | Visual text, not an audio transcript |
| G | Spanish master | Inaccessible or unverified | Unknown | No verified transcript; do not infer a language |
| H | Spanish master | Spanish before and after restart | Spanish then Urdu | Caption preference persistence issue observed |

All cases require the evidence listed. Never infer a source-language mismatch if no source or selected track was verified.

## Where a transcript API fits

[TubeText Facebook Video Transcript](https://apify.com/tubetext/facebook-video-transcript) is designed for public Facebook video and Reel links. Its [public output schema](https://apify.com/tubetext/facebook-video-transcript/output-schema) lists a detected spoken `language`, plain `transcript`, `timestampedText`, duration and status; optional subtitle formats are described in the [input options](https://apify.com/tubetext/facebook-video-transcript/input-schema).

The schema does not establish an original/translated audio track ID, selection of a viewer's regional audio track, the viewer's caption preference, or text positions on the image. A successful row is therefore not proof it matches a particular logged-in playback session. A skipped/error or no-speech result is not evidence that the creator provided no captions. Use manual verification for embedded text and translation labels; for original-language fidelity use the authorized master or independently verified original track.

For text-only research, a separate transcript can be readable without changing the Facebook player. For publication or accessibility, review timing, language tags, speaker identity and the content with the intended playback version before delivery.

This is a static verification checklist. No video, audio, Actor or language settings were tested or changed for this example.
