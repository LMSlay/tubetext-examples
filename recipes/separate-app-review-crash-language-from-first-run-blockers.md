# Separate crash language in app reviews from first-run blockers

A one-star report that an app had to be closed can describe several different experiences: a process exiting unexpectedly, a frozen screen, a required signup step the user could not finish, or a problem with an external service. These require different investigations. Do not calculate crash incidence from review keywords.

## Build an evidence-preserving triage sample

Use [TubeText's App Store and Google Play review tool](https://apify.com/tubetext/google-play-reviews-ai) for a bounded, permitted sample. The [output schema](https://apify.com/tubetext/google-play-reviews-ai/output-schema) includes review text, rating, date, app ID and version when available, and Google Play developer reply fields. Preserve request platform, country/language and actual observation time separately. Assign a local observation identifier; the public schema does not promise a stable native review ID. Do not combine different observations as if they identify one person.

For each usable review, note the literal symptom, the task attempted, any stated obstacle, and an evidence label. In particular:

| Description in review | First action |
|---|---|
| An explicitly stated signup/key/payment step blocked completion | Reproduce the onboarding step and inspect first-use funnel data. Do not diagnose a crash from it. |
| Process disappeared or returned unexpectedly to the launcher | Mark possible crash; check own authorized crash diagnostics for the relevant release. |
| Interface stopped responding | Mark possible responsiveness issue; check own ANR reports and reproduce. |
| Ambiguous "had to close" with no other detail | Keep unknown; seek corroborating evidence. |
| User says it worked after a change | Reported improvement only, not a confirmed fix across all users. |

If a review describes multiple distinct symptoms, retain each rather than forcing a single cause. Keep non-readable/error rows visible as coverage limitations. The category counts describe the reviewed sample of written observations, not unique users, sessions, market-wide incidents, or exact reliability rates.

## Static example

The rows below are invented. The `observed` label is caller-supplied after human reading, not an Actor output field. The toy implementation assigns one primary label per example; a real review may have multiple symptoms. It does not identify crashes automatically or call any network service.

```js
// Caller-supplied human classifications, not automatic diagnosis.
const symptom = (r) => {
  if (r.type !== 'review' || r.status !== 'ok' || !r.text?.trim()) return 'not-classifiable';
  switch (r.observed) {
    case 'explicit-setup-step': return 'setup-blocker-reported';
    case 'unexpected-exit': return 'possible-crash';
    case 'unresponsive': return 'possible-anr';
    case 'worked-after-change': return 'reported-improvement';
    default: return 'unknown';
  }
};
const base={type:'review',status:'ok',appVersion:'1.2'};
const input=[
 {...base,text:'Asked for a second account and a key; I gave up.',observed:'explicit-setup-step'},
 {...base,text:'App returned to the home screen during export.',observed:'unexpected-exit'},
 {...base,text:'The screen froze and would not respond.',observed:'unresponsive'},
 {...base,text:'Forced to close it. Nothing worked.',observed:'ambiguous'},
 {...base,text:'It worked after the update.',observed:'worked-after-change'},
 {...base,text:'',observed:'ambiguous'},
 {...base,type:'summary',text:'An aggregate report.',observed:'unexpected-exit'}
];
const expected=['setup-blocker-reported','possible-crash','possible-anr','unknown','reported-improvement','not-classifiable','not-classifiable'];
if (JSON.stringify(input.map(symptom))!==JSON.stringify(expected)) throw Error('classification');
const aggregate = input.filter(r=>r.type==='review'&&r.status==='ok').map(symptom);
if (aggregate.length!==6 || aggregate.filter(x=>x==='possible-crash').length!==1) throw Error('sample denominator');
console.log(aggregate);

```

## Validate the right problem

For your own Android app, [Android Vitals](https://support.google.com/googleplay/android-developer/answer/9859174?hl=en-EN) reports technical crash and responsiveness diagnostics with its own collection population and denominators. The authorized [Google Play reviews resource](https://developers.google.com/android-publisher/api-ref/rest/v3/reviews?hl=en) may include app-version codes and device information; do not assume a public review export offers those private account fields. Compare the relevant deployed version, device and observation window, reproduce the stated steps, and inspect authorized diagnostic events. A review and a crash cluster in the same version do not establish a particular review's cause.

Measure onboarding separately: start from eligible first launches, count actual completion of the required setup step, first successful task, and returning use with appropriately consented telemetry. Establish actual released version and measurement scope before evaluating a change. Public reviews can suggest what to investigate; they cannot establish conversion improvement or session-level fault rates. 

If using the optional review Actor, see [input schema](https://apify.com/tubetext/google-play-reviews-ai/input-schema) and [current pricing](https://apify.com/tubetext/google-play-reviews-ai/pricing). Review events and optional AI processing may have different charges; this example is static and has not run the Actor.
