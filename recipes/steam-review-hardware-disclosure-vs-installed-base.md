# What Steam review hardware can tell you about a crash

Valve's [review API](https://partner.steamgames.com/doc/webapi/IUserReviewsService) describes optional hardware the reviewer chose to show, reported by their Steam client. It can help reproduce a complaint. It cannot tell you which hardware every player uses, whether a reviewer ran the game on their disclosed setup at the time of the crash, or whether the hardware caused it.

## Record what you actually observed

- Count the reviews that matched your crash criteria, then count which of those actually included comparable hardware.
- Treat missing hardware as **unknown**, not as a different GPU or an unaffected player.
- Use the disclosed GPU, OS and hardware details to prioritize a reproduction, alongside the game build, options and driver version when available. Do not invent fields that the export does not return.

**Static example:** In a batch of 100 reviews, 20 mention a startup crash. Of those 20, eight disclose comparable GPU data and five list GPU A. Say “five of eight crash reports with comparable GPU data listed GPU A; twelve crash reports lacked comparable GPU data.” Do not call this a 62.5% crash rate for GPU A. The denominator for that rate would be all GPU A players in a defined period, with observed crash outcomes, not just reviewers with complaints.

Valve's [monthly Steam Hardware & Software Survey](https://store.steampowered.com/hwsurvey/) is a different voluntary, anonymous sample across Steam. It is not the installed base of the specific game and cannot fill the missing denominator. Start with [TubeText Steam Reviews Scraper](https://apify.com/tubetext/steam-reviews-scraper) for public review text and test your criteria on a small sample. If the export does not include hardware, keep that column unknown or validate it against the official response separately. This example used synthetic counts, not an Actor or Steam data run.
