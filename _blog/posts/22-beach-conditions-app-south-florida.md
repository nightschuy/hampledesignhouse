---
title: "Flagline: A One-Word Beach Conditions App for South Florida"
slug: beach-conditions-app-south-florida
description: "Flagline turns NWS rip current forecasts, UV and wave data into one word for South Florida beaches: Go, Maybe or Skip. A product design case study."
keywords: ["beach conditions app south florida", "rip current forecast fort lauderdale", "should i go to the beach today", "florida beach warning flags", "product design case study", "web app design fort lauderdale"]
category: "Case Study"
date: 2026-12-10
author: "Schuyler Hample"
excerpt: "Checking the beach takes five tabs. I designed an app that answers in one word, then built it."
---

# Flagline: A One-Word Beach Conditions App for South Florida

**Short answer:** Flagline is a beach conditions app I designed and built at Hample Design House in Fort Lauderdale. It answers one question for South Florida locals: should I go to the beach right now? It reads the National Weather Service surf forecast plus UV and wave data for seven beaches from Delray to Miami Beach, and gives back one word: Go, Maybe or Skip, with the reasons one tap away. It started as a product design concept. Now it runs on your phone.

Try it: [open Flagline](https://nightschuy.github.io/flagline/) on your phone, or [read the code on GitHub](https://github.com/nightschuy/flagline). Here's how it came together, including what's live, what's estimated, and what I'd still test.

## Why does checking the beach take five tabs?

If you live a few minutes from the water here, the honest answer to "should I go?" is spread across five places, and none of them talk to each other.

The lifeguard flag is only visible once you're standing on the sand. Rip current risk lives in a National Weather Service forecast. Seaweed lives in a university satellite bulletin. Water quality lives in a state health department table. UV lives in your weather app. Each source is good. Together they're a chore, so most people skip the check and find out in the parking lot.

That's a product design problem, not a data problem. The data exists. Nobody had put a decision on top of it.

## Who is a beach conditions app actually for?

Not surfers. Surfers already have forecasts built for them. Flagline is for people who live near the water, go often, and decide on short notice. They don't need a swell chart. They need to know whether this morning is worth the trip.

I designed around four needs:

- **One answer first.** The verdict fills the top of the screen before any number does.
- **The reason on request.** Every verdict opens to the signals behind it, each with its source and the time it updated.
- **Timing, not just status.** A best window for the day, because UV and surf shift by the hour.
- **Quiet alerts.** A ping only when something changes at a beach you saved.

## Where does South Florida beach safety data come from?

Four public sources cover almost everything, and the lifeguard flag outranks the other three. Here's each one and how it shows up in the build today.

| Signal | Source | What it tells you | In the app today |
| --- | --- | --- | --- |
| Lifeguard flag | Florida's [Beach Warning Flag Program](https://floridadep.gov/fco/fcmp/content/beach-warning-flag-program), standardized by state law in 2005 | Green is low hazard, yellow medium, red high, double red means the water is closed, purple means dangerous marine life ([flag meanings](https://www.volusia.org/services/public-protection/beach-safety/beach-warning-flags.stml)) | Estimated from the rip risk and labeled "Est." |
| Rip current risk and surf | The NWS Miami [surf zone forecast](https://www.weather.gov/beach/mfl) | Low, moderate or high rip risk for each coastal county, plus surf height | Live |
| Seaweed | USF's [Sargassum Watch](https://optics.marine.usf.edu/projects/saws.html) | A monthly regional outlook plus near-real-time maps | A sample value, labeled "Sample" |
| Water quality | Florida's [Healthy Beaches Program](https://www.floridahealth.gov/environmental-health/beach-water-quality/index.html) | Enterococci counts per 100 mL: good 0–35, moderate 36–70, poor 71 or more | A sample value, labeled "Sample" |

UV, wind, waves and water temperature come live for each beach from [Open-Meteo](https://open-meteo.com/), a free forecast service.

Two findings shaped the design. USF says its [monthly outlook](https://optics.marine.usf.edu/projects/SaWS/pdf/Sargassum_outlook_2026_bulletin08_USF.pdf) shouldn't be used to predict conditions at a specific beach, so seaweed needs local input before it can drive a verdict. And [no flag flying](https://www.volusia.org/services/public-protection/beach-safety/beach-warning-flags.stml) doesn't mean the water is safe, so Flagline never says "safe." It says Go, with a reminder to swim near a guard.

## How does a one-word beach verdict work?

The whole product rests on three levels. Skip is checked first, then Maybe. If neither applies, the answer is Go.

| Verdict | Triggered by | What the app says |
| --- | --- | --- |
| Skip | A red or double red flag, or a water-quality advisory | The reason, in one line |
| Maybe | High rip current risk, a purple flag, heavy seaweed, or UV of 8 or more | Fine for the sand; think twice about the water |
| Go | None of the above | Go, with a nudge to swim near a lifeguard tower |

Three choices made the rules work:

1. **A yellow flag stays a Go.** Medium hazard is an ordinary beach day here. Knocking it down to Maybe would make Maybe meaningless, so the yellow flag shows up in the Go message instead.
2. **An estimate never decides a Skip.** I haven't found a public feed of flag status, so the app shows the flag that usually matches the forecast and labels it as an estimate. Only a flag someone actually saw can turn a beach red.
3. **Three levels, no more.** A fourth level turns the answer back into a scale people have to interpret.

<figure><img src="/media/blog/flagline/flagline-verdicts.jpg" alt="Three phone screens of Flagline showing Go, Maybe and Skip verdicts for Lauderdale-by-the-Sea" width="1360" height="880" loading="lazy" decoding="async"><figcaption>The Today screen on a Go, a Maybe and a Skip day, from the app's demo mode.</figcaption></figure>

## What should a beach conditions app show on screen?

**Today.** The verdict takes the top third of the screen in 88 px type, with one sentence of why underneath. Four tiles show the signals behind it, each tagged Live, Est. or Sample, so you always know how real a number is. A row of hours shows the best window, so "Go" also tells you when.

**Beach detail.** Tapping the verdict opens its receipts: every signal with its source and update time, plus an hour-by-hour chart of UV and offshore wave height. The footer states the rule plainly. If the lifeguard flies a different flag, go by the flag.

**Map.** Pins carry the verdict word, not just a colored dot, so the map reads in grayscale and for color-blind visitors. The list underneath sorts beaches by distance, which answers the follow-up question: if not here, where?

**Alerts.** Alerts are about change, not status. You pick events like a purple flag going up or seaweed clearing, and the noisiest option, every flag change, starts off. Push notifications need a server, so for now the app shows what changed at your saved beaches since your last visit.

<figure><img src="/media/blog/flagline/flagline-detail-map.jpg" alt="Flagline's beach detail screen with an hourly UV chart, next to a map of seven South Florida beaches with a verdict on each pin" width="1360" height="1409" loading="lazy" decoding="async"><figcaption>Beach detail and the map, from the app's demo mode.</figcaption></figure>

The look stays quiet on purpose: sand and deep ocean ink, so the three verdict colors are the only loud thing on screen. Each verdict pairs its color with a word, the three colors differ in lightness as well as hue, and every tap target is at least 44 px.

## How long did it take to go from concept to working app?

About a day. I designed the screens one evening and shipped the working app the next morning.

The build is a small React app with no server of its own. It reads the NWS and Open-Meteo data straight from your browser, so it costs nothing to host and there's no account to create. It's AI-accelerated the same way my client work is: I make the design and product calls, and AI does a lot of the typing. The rules that decide Go, Maybe or Skip are covered by automated tests, because a beach app that's wrong about a red flag isn't a beach app.

If you've been told a custom build takes a quarter, [here's how a focused one ships in days](/blog/website-in-days-not-months/).

## What would I test before calling it done?

Before going further, I'd want three answers:

1. **Is there a live feed of flag status?** I haven't found one that covers every beach. The real version may need a partnership with local ocean rescue, or reports from people on the sand.
2. **Do people trust one word?** I'd put the Today screen in front of five to eight locals and ask what they'd do after reading "Go" or "Maybe."
3. **Where should the Maybe line sit?** UV 8 and high rip risk are starting points. Real use would show whether Maybe shows up too often to mean anything.

## What does a beach app have to do with your business?

More than it looks. Most businesses hand their customers the beach problem: the answer exists, but it's split across a pricing page, an FAQ, a booking tool and a phone call. A clinic's "can I get seen this week?" A restaurant's "can we get a table for eight on Saturday?" A contractor's "do you even work in my area?"

The pattern that fixed Flagline fixes those too: a confident answer first, with the evidence one tap away. It's the same instinct behind the [schuy.xyz case study](/blog/schuy-xyz-artist-portfolio-case-study/), where three audiences each got one clear next step. An AI builder will give you pages. Deciding what the one answer should be takes knowing your business. [More on that here.](/blog/ai-website-builder-vs-designer/)

---

## FAQ

**Is there a beach conditions app for Fort Lauderdale and Miami?**
Flagline is a free web app covering seven beaches from Delray Beach to Miami Beach, built on National Weather Service surf forecasts and Open-Meteo data. For official conditions, check the [NWS Miami beach forecast](https://www.weather.gov/beach/mfl) and the lifeguard flag.

**What do the beach warning flag colors mean in Florida?**
Green means low hazard, yellow medium, red high, and double red means the water is closed to the public. Purple means dangerous marine life, and no flag at all doesn't mean the water is safe ([details](https://www.volusia.org/services/public-protection/beach-safety/beach-warning-flags.stml)).

**Where can I check the rip current risk for Broward beaches?**
The National Weather Service office in Miami publishes a surf zone forecast for Coastal Broward, Palm Beach and Miami-Dade with a low, moderate or high rip current risk. Flagline reads that forecast directly.

**Is Flagline a safety app?**
No. It's a design concept that summarizes public forecasts, and the lifeguard's flag and instructions always win. Use it to decide whether to go, then follow the tower once you're there.

**Can you build an app like this for my business?**
Yes. Small web apps, booking tools and dashboards that turn scattered information into one clear answer are a good fit for the studio, and a focused build can [ship fast](/ship/). [Tell me what you're building.](/#contact)

---

*Hample Design House is an AI-accelerated web and brand studio in Fort Lauderdale, serving Miami and South Florida. Got a question your customers keep asking? Let's make the answer obvious. [Start a project.](/#contact)*
