# SmartMetal

*Started: May 2026 · Status: active*

## What it is
A small suite of tools for sheet-metal tradesmen — a website with free field calculators and courses, plus apps that put the same math in your pocket:

- **Offset** — field calculator for fitting layout. Pick a fitting, enter duct size and angle, get the cut length with a to-scale drawing and tape-measure fractions. No mental trig on a ladder. Shipped on the App Store.
- **Site Walk** — voice-and-photo site surveys. A foreman walks a building talking; the app infers which area each note came from, flags the things that change what a job costs, and generates a written report as `.docx` and `.pdf`. With Apple for review as of Aug 2026; it will list as **SM Site Walk** on the App Store shortly after it clears.
- **Foreman** — jobsite daily log and punch list, with AI reads on site photos. Live as an installable web app; a native iOS build is on the backlog, not shipped.
- **Courses** — free gamified training on the site. Jobsite Basics and Certificate of Qualification prep are both live; more are stubbed.

## Why I built it
I came up in sheet metal, ran crews as a senior foreman, and now estimate. The tools tradesmen actually get are a phone calculator and a wet notebook. Offset started as the one piece of math I watched people get wrong most often. Site Walk answers the harder version: everything a foreman knows about a building dies in his head between the walk and the bid.

## Links
- Website — <https://smartmetal.ca>
- Offset on the App Store — <https://apps.apple.com/ca/app/sm-offset/id6781870096>
- Foreman (web app) — <https://smartmetal-foreman.vercel.app>
- Courses — <https://smartmetal.ca/courses>
- Repo: `Evanss09/smartmetal-v2` (private)

## Stack
Next.js 16 / React 19 / TypeScript / Tailwind 4 on Vercel · Supabase for auth and entitlements · the iOS apps are React + Vite wrapped in Capacitor 8 · Anthropic and Groq SDKs for transcription and synthesis · `SFSpeechRecognizer` for on-device snippets · `docx` and `@react-pdf/renderer` for report generation · Resend for delivery · Apple App Store Server Library for purchases.

## Status
Active. As of Aug 2026: Offset is on the App Store, Site Walk is with Apple for review, Foreman is live on the web and unshipped on iOS. Architecture decisions live as ADRs in the repo — reports organised by area, AI selects but never judges, credits as consumables rather than a subscription. The constraint running through all of it: the network can *grant* an entitlement but never *permit* one, because these apps run in mechanical rooms with no signal.

## Screenshots

![Two-elbow offset with live drawing](assets/offset-two-elbow-diagram.png)
*Two-elbow offset — enter the duct size and angle, the drawing redraws to scale and the cut joint comes back in tape-measure fractions.*

![Offset fitting picker](assets/offset-round-fittings.png)
*Round fittings — pick the shape you're actually making.*

![Rectangular fitting calculator](assets/offset-rect-calculator.png)
*The rectangular side of the same calculator.*

![Tools list](assets/offset-tools.png)
*The rest of the toolbox: duct resizer, equivalent duct, fraction converter, right triangle, arc length.*
