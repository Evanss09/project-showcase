# Pinnacle

*Started: July 2026 · Status: active*

## What it is
A one-stop system for tracking and watching the highest level of human competition — finals, elimination games, world championships, and one-off world-class feats. Nothing else qualifies. Most days nothing is on, and the dashboard says so plainly; that's correct behaviour, not an empty page.

Everything generates from a single `events.yaml`. A build script validates the data, hand-writes two ICS calendar feeds (RFC 5545 folding, CRLF, zero alarms) and bakes the event data into a static dashboard published on GitHub Pages. One feed is **Locked** — confirmed dates and times; the other is **Radar** — announced but unscheduled. Both are silent by design: no alarms, no busy-blocking, all times UTC so any calendar client converts them for you.

A scheduled cloud routine runs a daily intake: it fills in results for events that just ended, is built to file the single best highlight video for each into a permanent vault linked back to the event, then prunes the event a week later. The vault has been kept by hand so far — see the case study below for why. A weekly refresh re-verifies every upcoming locked event and adds newly-confirmed elimination games.

## Why I built it
I kept missing the only sporting events I actually care about — the ones with a trophy on the line — while a feed of regular-season noise scrolled past. Pinnacle inverts that: instead of filtering a firehose down, it starts from zero and only admits an event that clears the bar.

## Stack
Python 3, PyYAML, static HTML/CSS/JS, GitHub Pages, scheduled cloud routines. No API keys, no paid services, no database — YouTube channel IDs are scraped keylessly and highlight links verified through the public oEmbed endpoint.

## Status
Live and public as of Aug 2026 — both calendar feeds and the dashboard are deployed, and the daily intake and weekly refresh run unattended on schedule. The highlight verifier lost network egress to YouTube in late July and again through early August; it reports working again as of 10 Aug 2026, and the vault has been kept by hand in the meantime.

That outage is the part I learned the most from, and it has its own write-up: **[Pinnacle: the bug was silence](../case-studies/pinnacle-silent-failure.md)**.

## Links
- Dashboard — https://evanss09.github.io/pinnacle/
- Repo — https://github.com/Evanss09/pinnacle

## Screenshots

![Pinnacle dashboard](assets/dashboard.png)
The live GitHub Pages dashboard — next event with countdown, the highlight vault, and the seven-day locked schedule.
