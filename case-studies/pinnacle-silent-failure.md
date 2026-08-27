# Pinnacle: the bug was silence

*Pinnacle · Aug 2026 · 3 min read*

## The problem
Pinnacle only tracks the highest level of human competition — finals, elimination games, world championships, one-off world-class feats. Nothing else qualifies. When one of those events finishes, the part I actually care about is the highlight: the single best video of the thing that happened, filed into a permanent vault and linked back to the event, so that a year later the event is still there as something you can watch rather than a row that expired.

A scheduled cloud routine does that intake every morning. It fills in results for events that just ended, is meant to file the highlight, then prunes the event a week later. Every highlight link is verified against YouTube's public oEmbed endpoint before it goes in the vault — no dead links, no guesses.

## What I tried first
The verifier was a `curl` to the oEmbed URL. Simple, keyless, no dependencies. It worked fine when I ran it locally, which is where I tested it.

The cloud routine that actually runs the intake has no network egress to youtube.com. So from Jul 23–27 2026 the `curl` failed every single morning. And the routine's own instructions said to skip anything it couldn't verify — a sensible rule that quietly turned a permanent infrastructure failure into the answer "no highlight exists yet."

## What broke
For five days the intake did everything else correctly. It filled in results. It pruned expired events on schedule. It committed cleanly every morning and reported success. It added zero vault entries and never said so.

Seven finished events sat unvaulted before I noticed. Four of them were moments worth keeping — two Tour de France stages, the final day of the CrossFit Games, and a Starship flight — and I backfilled those by hand. The other three I judged mid-competition standings rather than all-time moments and deliberately left out; one of them, a Tour stage, I ended up vaulting by hand twelve days later once a usable highlight surfaced.

The stranded highlights weren't the interesting part. The interesting part is that a routine reporting success every day for five days was the failure. Silent data loss is the worst shape a bug can take, because nothing in the system is asking to be looked at.

So the fix wasn't to make verification more reliable. It was to make failure loud, in two places:

- **The routine now holds and escalates.** A finished event it couldn't verify is held, not pruned, and the failure gets reported as a blocked verifier rather than folded into "nothing qualified." Those are two different outcomes and only one of them is silent.
- **The build warns independently.** `build.py` fires a warning when a finished event is about to be pruned with no vault entry against it. That tripwire runs on my machine, in plain Python, and doesn't depend on the routine following its own instructions — which is the point, because the first failure was exactly a rule being followed correctly to a wrong conclusion.

The first of those earned its keep almost immediately. In early August the workaround I'd documented turned out to be wrong too: the replacement verifier came back 403 morning after morning for a solid week. This time the routine held the event instead of quietly dropping it — the hold was written into the record by the second morning, and by the third it was escalating to my phone. The first outage was invisible for five days. The second was visible in the record from the first morning, and impossible to ignore by day three.

## Where it stands
The underlying cause was the sandbox's network policy blocking the host. As of 10 Aug 2026 the routine reports egress working again and has its verifier pointed back at the original `curl`.

I'd hold that loosely. Those August commits changed documentation, and no vault entry has ever been written by the routine itself — every entry in the vault to date I put there by hand, including the ones added during and after the outage. The next event that finishes is the real test, and the tripwire is what will tell me if it fails.

Which is the honest ending. The bug I fixed wasn't the broken verifier — that broke again, the same way, a week after I "fixed" it. What I fixed was the system's willingness to fail without mentioning it.

---

*Pinnacle is live at [evanss09.github.io/pinnacle](https://evanss09.github.io/pinnacle/), the code — tripwire included — is at [Evanss09/pinnacle](https://github.com/Evanss09/pinnacle), and the short version is [back in the showcase](../pinnacle/).*
