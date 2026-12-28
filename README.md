# Kende Daniel Rethelyi

I study computer science at KIT in Karlsruhe. I build fleet planning software, design parts for a rescue robot and make games for students learning to program with AI agents.

[Portfolio](https://kendedanielrethelyi.de/) · [CV in English](https://kendedanielrethelyi.de/cv/en/) · [Lebenslauf](https://kendedanielrethelyi.de/cv/) · [LinkedIn](https://www.linkedin.com/in/kende-daniel-rethelyi-b8647a363/)

## What I’m building

- **[Gapweaver](https://kendedanielrethelyi.de/projects/#gapweaver)** · I lead technical development on a flexible search and rescue robot. I designed the three-cord steering mechanism and the front camera mount in CAD.
- **[SimuFleet](https://kendedanielrethelyi.de/projects/#simufleet)** · I build a dashboard to help operators decide which vehicles to switch to electric. It compares costs and payback by route and shows when each vehicle can charge within the depot’s power limit.
- <img src="assets/visavi-icon.png" width="20" height="20" align="absmiddle" alt=""> **[Visavi](https://kendedanielrethelyi.de/projects/#visavi)** · I work on software design and privacy for a platform where applicants can find employers, track their German work visa applications and share experiences.
- **[PionierGarage IT](https://pioniergarage.de/)** · Five of my pull requests were merged into GROW, including [event pages](https://github.com/pioniergarage/growx/pull/160) and [signups](https://github.com/pioniergarage/growx/pull/157). [Registration](https://github.com/pioniergarage/growx/pull/161) saves answers only after sign-in and handles retries without duplicate entries. [Video embeds](https://github.com/pioniergarage/growx/pull/152) load after opt-in and disappear on withdrawal. I also built [contact and partnership forms in three languages](https://github.com/pioniergarage/pionier-garage-site/pull/52).

## Teaching

**[Informatik-Wintercamp 2027](https://bwinf.de/mehr-informatik/chancen/workshops/) · BWINF workshop mentor · March 2027**

I’m preparing a two-day workshop for **15 secondary school students**. They’ll use AI coding agents to build bots for [Frostbyte](https://frostbyte-wintercamp-arena.thelivingpixel.chatgpt.site/), the arena I built for the workshop. When a bot takes a detour or overbids at auction, students can replay the match, inspect the code and write a test to catch the mistake.

## Recent releases

| Project | What you can try |
| --- | --- |
| [Frostbyte](https://frostbyte-wintercamp-arena.thelivingpixel.chatgpt.site/) | Pit bots against each other in three games and replay matches to see where a strategy went wrong. |
| [Still](https://kende-daniel-rethelyi.itch.io/still) | Start an offline Android focus session with one of five soundscapes. With optional read-only calendar access, the timer can leave five minutes before the next appointment. |
| [BLOCKSPIRE](https://kende-daniel-rethelyi.itch.io/blockspire) | Clear a board with three pieces in 48 puzzles in version 1.2. The [open-source TypeScript engine](https://github.com/LivingPixel-pixel/blockspire) has 73 tests, including 290 simulated games with no stalls detected. |
| [Misaligned](https://kende-daniel-rethelyi.itch.io/misaligned) | Navigate shifting corridors by sound. I led the team that won **first place at HACK//OPS Game Jam Karlsruhe 2026**. Chapter I includes sound captions and reduced motion. |

<details>
<summary>See the CAD models, early dashboard, Visavi logo and gameplay</summary>

**Gapweaver**

<p><img src="assets/rubblebot-steering-profile.jpg" width="280" alt="Early Gapweaver CAD concept in a bent steering configuration."> <img src="assets/rubblebot-camera-front-profile.jpg" width="280" alt="Front view of the CAD concept showing the central camera mount and three supports."></p>

**SimuFleet**

<p><img src="assets/logitrans-dashboard-profile.jpg" width="280" alt="Earlier SimuFleet prototype comparing fleet replacement costs."> <img src="assets/logitrans-charging-plan-profile.jpg" width="280" alt="Simulated charging schedule showing prices and charging windows for each truck."></p>

**Visavi**

<a href="https://kendedanielrethelyi.de/projects/#visavi"><img src="assets/visavi-logo.png" width="280" alt="Visavi"></a>

**Misaligned**

<p><img src="assets/misaligned-vision-profile.jpg" width="280" alt="Misaligned gameplay showing the Vision exam and a folded hallway."> <img src="assets/misaligned-rotation-profile.jpg" width="280" alt="Misaligned gameplay showing the rotating corridor puzzle."></p>

</details>

## Selected engineering projects

- **[TrackGuard](https://github.com/LivingPixel-pixel/trackguard-localization)** · I led a team of five working on seven-camera vehicle tracking. On a two-lap development replay with a known starting pose, the tracker produced estimates for **411 of 460 frames** with **17.5 cm root mean square position error**. [Replay and error charts](https://livingpixel-pixel.github.io/trackguard-localization/)

  <p><img src="assets/trackguard-replay.gif" width="280" alt="Replay of the TrackGuard development run with position and yaw error charts."> <img src="assets/schubki-hackathon-2026-profile.jpg" width="280" alt="TrackGuard project poster for the SchubKI National AI Hackathon 2026."></p>

- **[SilenceAI](https://github.com/Jokel8/silenceai)** · I co-founded the German Sign Language recognition project, coordinated the team and presented our prototype. We reached the **GROW 2025/26 final at KIT**. The second image shows a later browser prototype.

  <p><img src="assets/silenceai-prototype-profile.jpg" width="280" alt="SilenceAI prototype interface."> <img src="assets/silenceai-verstehen-profile.jpg" width="280" alt="A recorded DGS example with a recognition result in the later prototype."></p>

  <sub>“Verstehen” by 134.130.170.112 via <a href="https://signdict.org/entry/3561">Wikisign / SignDict</a>. Resized and annotated with the classifier result under <a href="https://creativecommons.org/licenses/by-sa/3.0/de/">CC BY-SA 3.0 DE</a>.</sub>

- **[CraftGPT](https://github.com/LivingPixel-pixel/CraftGPT)** · I designed a workflow for previewing and revising AI-generated Minecraft builds before placing them. The experimental release includes [builds for seven game versions](https://github.com/LivingPixel-pixel/CraftGPT/blob/main/docs/V1_VALIDATION.md).

  <p><img src="assets/craftgpt-wolf-profile.jpg" width="280" alt="Wolf structure previewed in Minecraft with CraftGPT."> <img src="assets/craftgpt-snowman-profile.jpg" width="280" alt="Snowman structure built in Minecraft with CraftGPT."></p>

- **[Climate Canopy](https://github.com/LivingPixel-pixel/climate-canopy)** · I designed and developed an open-source climate journal that stores data in the browser, with AI assistance. [Try the beta](https://climate-canopy-lab.thelivingpixel.chatgpt.site/)

  <p><img src="assets/climate-canopy-home-profile.jpg" width="280" alt="Climate Canopy starting screen for the footprint journal."> <img src="assets/climate-canopy-act-profile.jpg" width="280" alt="Climate Canopy garden and action planner for footprint experiments."></p>

## Open source and research

- **[WattSeal](https://github.com/Daminoup88/WattSeal).** Five merged contributions to a desktop energy monitor, including [German localization](https://github.com/Daminoup88/WattSeal/pull/137), [configurable process count](https://github.com/Daminoup88/WattSeal/pull/135), [close preferences](https://github.com/Daminoup88/WattSeal/pull/146), [hardware tooltips](https://github.com/Daminoup88/WattSeal/pull/134) and [responsive chart headers](https://github.com/Daminoup88/WattSeal/pull/145).

  <p><img src="assets/wattseal-upstream-dashboard-profile.jpg" width="280" alt="WattSeal desktop energy monitor dashboard."> <img src="assets/wattseal-responsive-640px-profile.jpg" width="280" alt="WattSeal chart header at a narrow window width after the responsive layout contribution."></p>

- **[Newman polynomials](https://github.com/LivingPixel-pixel/newman-polynomial-degree-obstructions).** Initiated and supervised an AI research workflow that produced a manuscript, proofs and exact computational certificates for a restricted problem.

  <p><img src="assets/newman-manuscript-profile.jpg" width="280" alt="Opening page of the Newman polynomials research manuscript."> <img src="assets/newman-verifier-profile.jpg" width="280" alt="Exact computational certificate verification for the Newman polynomial project."></p>

[Contact me](https://kendedanielrethelyi.de/#contact) for collaborations, internships or speaking invitations.
