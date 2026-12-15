# Check whether vocal isolation improves transcription before making it the default

An isolated voice can sound clearer and still lose words or timing. Compare it with the original mix on the same material before adding preprocessing to every transcription job.

1. **Pick and label matched samples.** Use recordings you are authorized to process. Preserve the original mix. Choose the same time ranges for both versions, including quiet speech, overlapping sound, proper names, and a cleaner control. Review the words and timing directly against the source and note any references that remain uncertain.
2. **Change only the audio input.** Keep the transcription model, language, prompts, cut, and scoring rules the same. Align both outputs to the original timeline; check any introduced delay or padding rather than assuming stems and mix start at the same moment. Review the two copies without labels if practical.
3. **Compare the errors that matter.** Count missing or substituted words against the reviewed reference. Also compare names, short syllables, where captions begin and end, and regressions on clean clips. Report uncertain reference ranges separately. Clearer sound or a better average alone does not justify a default that fails a required quality check.
4. **Compare total cost and latency.** Include the separation step, transcription and needed review or retries, using observed cost or clearly marked estimates. If isolation helps only a specific type of clip, consider that scope rather than changing all inputs. If the difference is inconclusive, keep the original default and retain the original files.

**Fabricated decision:** An isolated copy fixes two ordinary words but drops the only mention of a required name and adds processing time. Record both effects. If accurate names are required, do not make isolation the default on that evidence.

[DubTitlerr issue #111](https://github.com/XenaRathon/DubTitlerr/issues/111) asks for a comparison before making vocal separation the default; it is not a published benchmark. The [Demucs documentation](https://github.com/facebookresearch/demucs#separating-only-drums-or-vocals) notes that requesting only vocals still performs separation on the mix. This checklist does not promise better accuracy, lower cost, or a TubeText vocal-isolation feature.
