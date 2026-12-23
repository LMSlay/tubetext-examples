# Extract podcast claims with a timestamped evidence ledger

For research transcripts, a single extraction schema can work across technology, news, business or interviews without first classifying the episode's genre. The important distinction is between what the recording appears to say and whether a statement is independently true.

## Preserve the evidence

Use a transcript from a recording you are authorized to access. Keep stable episode and rendition identifiers from your own source records, original text, available timestamps, publication/collection dates and transcript version. [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) documents timestamped text and optional segment and chunk controls. See its [input schema](https://apify.com/tubetext/podcast-transcript/input-schema) and [output schema](https://apify.com/tubetext/podcast-transcript/output-schema). If optional fields are absent in the returned dataset, do not invent them. The input describes beta speaker labels inferred from the text/turn-taking, not verified speaker identity. Preserve unknown speakers as unknown, and do not assign names from a show description.

A suggested extraction instruction for already available text:

> Extract potentially useful statements, decisions, numbers, opinions, forecasts, disagreements and unresolved questions. For every item preserve an exact supporting excerpt and its original cue reference. Keep the inferred summary separate from the excerpt. Label an assertion as a reported claim, a future expectation as a forecast, and a judgment as opinion. Mark unclear or incomplete passages as unknown instead of filling in missing words. Do not identify speakers unless the source establishes their identity. Do not present any assertion as verified merely because it occurs in the transcript.

For long episodes, overlapping chunks may be useful. Keep original cue references across chunks, not offsets relative to each chunk. A missing original time is unknown. Merge repeated observations of the same cue and excerpt; retain distinct statements from different times or episodes, even if wording is identical. Genuine contradictions should be retained for review rather than automatically settled. Only quote short excerpts that are necessary and permitted. Even a matching transcript excerpt may be a transcription error; listen to the original recording before treating it as a verbatim quotation for publication. Verify external claims with independent records before relying on them.

## Static toy example

Every utterance below is invented; none comes from a real episode. Here cue, record and classification are caller-side values, not documented native output fields. The check compares proposed excerpts with original saved cues; it does not run an AI model, identify a speaker, verify truth or call an Actor.

```js
const cues=[
 {episode:'E1',record:'v1',cue:'a',start:300,end:310,text:'We had 100 active users.',speaker:null},
 {episode:'E1',record:'v1',cue:'b',start:310,end:320,text:'I expect 200 next month.',speaker:null},
 {episode:'E1',record:'v1',cue:'c',start:320,end:330,text:'I think that estimate is too high.',speaker:null},
 {episode:'E2',record:'v1',cue:'d',start:20,end:28,text:'We had 100 active users.',speaker:null}
];
const proposals=[
 {episode:'E1',record:'v1',cue:'a',excerpt:'100 active users',kind:'reported-claim'},
 {episode:'E1',record:'v1',cue:'a',excerpt:'100 active users',kind:'reported-claim'}, // overlap repeat
 {episode:'E1',record:'v1',cue:'b',excerpt:'200 next month',kind:'forecast'},
 {episode:'E1',record:'v1',cue:'c',excerpt:'too high',kind:'opinion'},
 {episode:'E2',record:'v1',cue:'d',excerpt:'100 active users',kind:'reported-claim'},
 {episode:'E1',record:'v1',cue:'b',excerpt:'200 verified subscribers',kind:'reported-claim'},
 {episode:'E1',record:'v1',cue:'missing',excerpt:'confirmed',kind:'reported-claim'}
];
const evidence=[], rejected=[], seen=new Set();
for(const p of proposals){
 const c=cues.find(r=>r.episode===p.episode && r.record===p.record && r.cue===p.cue);
 if(!c||!p.excerpt||!c.text.includes(p.excerpt)){rejected.push(p);continue;}
 const k=JSON.stringify([c.episode,c.record,c.cue,p.excerpt,p.kind]);
 if(seen.has(k))continue;
 seen.add(k);evidence.push({...p,start:c.start,end:c.end,speaker:c.speaker,verification:'not-externally-verified'});
}
const assert=x=>{if(!x)throw Error('audit failed')};
assert(evidence.length===4);
assert(rejected.length===2);
assert(evidence.filter(r=>r.kind==='reported-claim').length===2);
assert(evidence.find(r=>r.kind==='forecast').start===310);
assert(evidence.find(r=>r.kind==='opinion').start===320);
assert(evidence.every(r=>r.verification==='not-externally-verified'));
assert(evidence.every(r=>r.speaker===null));
console.log({evidence:evidence.length,rejected:rejected.length});
```

The result preserves the reported statements from both episodes, the forecast and the opinion separately. It drops one duplicate chunk observation and rejects unsupported or unlocatable excerpts. A substring match is only an initial validity test: it does not detect negation, altered meaning or missing context. A human reviewer should read adjacent cues and the source media, then verify facts independently as appropriate. A source ledger cannot establish coverage of unprocessed or inaccessible sections.

For optional processing, check [current pricing](https://apify.com/tubetext/podcast-transcript/pricing) and any separate model or human-review costs. This is an offline methodology example, not a tested transcript extraction or a guarantee of complete or accurate results.
