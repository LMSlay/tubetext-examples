# Estimate meeting transcription costs without mixing server, bot, and audio hours

A one-hour booking, one hour of server uptime, and one billed hour of transcription are not interchangeable. Compare a live bot with another live bot first. Compare post-meeting transcription separately if you already have authorized recordings and don't need live captions.

## Work through a small, fictional batch

Two 30-minute meetings overlap completely. Each has one bot connected for 30 minutes. Each recording has two separate 30-minute speaker channels. The example self-hosted server stays running for 24 hours and can handle both meetings concurrently, an assumption to check during capacity planning.

| Meter | Quantity | What to verify |
| --- | ---: | --- |
| Server uptime | 24 server hours | Include time idle. Add any storage, IP, or transfer charges separately. |
| Hosted capture | 1 bot hour | Save join and leave times per bot. Verify how waiting rooms, no-shows, retries, and rounding are charged; scheduled duration alone doesn't tell you. |
| Post-meeting audio | 1 audio hour mixed, or 2 channel hours if processed separately | Check actual submitted durations, channel-processing settings, and whether retries count. |
| Optional cleanup | 0 unless requested | Record the separate usage if a cleanup or summarization model runs. |

[EC2's lifecycle docs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html) distinguish running compute from persistent storage or IP charges. [Vexa's public API pricing](https://vexa.ai/pricing) lists $0.30 per bot-hour for capture and $0.20/hr for optional live transcription. Under a simplified assumption of one billed hour for each meter, those example meetings would cost $0.30 for capture, or $0.50 for capture plus live transcription, before credits and tax. Neither is an invoice: use the provider's actual metered durations and don't add post-meeting transcription unless you run it too.

For one concrete file-processing example, [ElevenLabs documents](https://elevenlabs.io/docs/api-reference/speech-to-text/convert) that enabling independent multichannel transcription bills each channel for the full duration. Returning one combined transcript doesn't change that meter. Don't mix down separate tracks solely to save money if you need attribution or one track would become hard to hear.

## Decide what to buy or build

- **Need the transcript during the call?** Compare capture and live transcription together, with peak concurrency and join failures included. A file transcriber is not a replacement for a meeting bot.
- **Already have an authorized, accessible recording?** Check that it contains both sides, then compare post-meeting file processing. [TubeText's Any Video & Podcast Actor](https://apify.com/tubetext/any-video-podcast-transcript) is a post-meeting option for supported accessible URLs, not a bot that joins a call. Check its current event prices rather than applying another provider's hourly rate.
- **Already have a usable native transcript?** Export and verify completeness before buying another pass. A no-show, duplicate capture, or incomplete transcript can still create cost. Track gross charges, credits and cash billed separately, then divide by usable exports, not merely jobs started.

Static calculation only. No meetings were joined, transcription jobs run, or provider bills tested.
