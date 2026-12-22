# Awesome Opus 5.6

[한국어](README.md)

Source videos, articles, and code are not mirrored. What is kept in this repo, and what stays a link, is in [CATALOG.md](CATALOG.md).

Setup, tool surface, and pasteable prompts: [PLAYBOOK.md](PLAYBOOK.md) (Korean), [PLAYBOOK.en.md](PLAYBOOK.en.md).

The short list. Each title opens the original in a new tab.

https://htmlpreview.github.io/?https://github.com/y2k7380/awesome-opus-5.6/blob/main/docs/index.html

The previous URL was served as plain text, so the browser would not open it as a page. GitHub Pages cannot be turned on with this token.

A launch-day survey of **Claude Opus 5.6** (Anthropic, 21 December 2026): official demos, customer write-ups, independent evals, and what people actually shipped in the first 24 hours.

The clips that blew up are not from a native video model. Almost all of them are **3D, simulation, and motion written as code**, or computer use with a mouse. Compiled **22 December 2026, 09:00 KST**. Community posts are creator claims. Benchmarks cite a source. November "stealth Opus 5.6" clips are excluded; archives are linked at the bottom.

## Contents

- [At a glance](#glance)
- [Why it spread](#why)
- [Official demos](#official)
- [Code-built video and 3D](#video)
- [Games](#games)
- [Coding and agents](#code)
- [Drawings, CAD, 3D printing](#cad)
- [Finance, law, research](#knowledge)
- [Computer use](#computer)
- [Benchmarks](#bench)
- [Where it runs, and what it costs](#where)
- [How to aim it](#prompts)
- [What to discount](#caveats)
- [Reading](#reading)
- [Other lists](#lists)

<a id="glance"></a>
## At a glance

| | |
|---|---|
| Model ID | `claude-opus-5-6` |
| Release | 21 Dec 2026, with Sonnet 5.6. [Announcement](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) |
| Price | $4 / $20 per million input / output tokens, same as Opus 5.5. Fast mode $8 / $40, up to ~2.5x, on Google Cloud; Claude Platform later |
| Context | 1M tokens ([product page](https://www.anthropic.com/claude/opus)). 128K output cap is from the [release tracker](https://aireleasetracker.com/model/anthropic/claude-opus-5.6), not restated on the product page |
| Reasoning | Thinking is always on. Turning it off returns an API error |
| Best at | Long coding agents, vision and spatial work, code-built 3D and video, document reconciliation, mouse control |

<a id="why"></a>
## Why it spread

1. **Fable-class scores at Opus prices.** Artificial Analysis Intelligence Index v5.1: 65, ahead of Fable 5.2 (62), GPT-6.3 Astra (61), and Gemini 4 Neon (59). [OfficeChai](https://officechai.com/ai/claude-opus-5-6-benchmarks-sonnet-5-6-benchmarks/) counts 13 of 16 system-card results above Fable 5.2, and 12 best-in-table, at half Fable's token price ($8 / $40).
2. **Video with no video model.** Three.js, Blender, SVG, shaders. Optional FFmpeg. The dinosaur, the jigsaw, the Golden Gate Bridge, and the sequoia-to-atom zoom are this kind of work.
3. **A hand.** A 144-piece jigsaw with no picture, mouse only: 5/5 in 13–17 minutes. Opus 5.5 finished 0/5.

<a id="official"></a>
## Official demos

From the [claude.dev playbook](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/) (Addy Osmani, 21 Dec 2026) and the [announcement](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6). Same prompt versus Opus 5.5 unless noted.

| Task | Opus 5.6 | Opus 5.5 | Source |
|---|---|---|---|
| Triceratops in a forest, ~32h, no scans or photos, 3D software only | Crinkled eyelids, scarred horns, dappled light that matches the path | Fine scene, weaker dinosaur | Jeremy Berman. [Playbook](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/), [side-by-side](https://x.com/claudeai/status/2135145199773073510) |
| 12 repair drawings → one contractor bid page | All 31 checked quantities, windows, and doors, 5/5 | Read a 25 ft cornice as 15 ft | Joyce Ye |
| Chess engine from a rules file, one hour | Trained a small net on self-play without being asked. Won 98/100 | Lost those games | Eugene Yan |
| Round camera-head board, then grow the center hole from 12 mm to 22 mm | Passed all 70 checks in 3/5 at max; 4/5 after one shared review | 0/5 both rounds | Jing Ong |
| 144-piece jigsaw, no picture, mouse, 900-action cap | 5/5 in 13–17 min | 0/5, 27–43 pieces | Alex Becker |
| 300-piece Earth puzzle, mouse | All 300 | 28 | claude.dev |
| Browser tab that boots a desktop OS, 10-minute cap | 3/5 | 0/5, called the limit too short | Announcement |
| Same task, 12 hours | Boot in 35 s | About 2 min | claude.dev |
| Unload a ship of 360 containers | All 360 in ~4 h of simulation | 89 | Kevin Bai |
| Classifier for 29 objects from one photo each, trained on its own drawings | Higher mean accuracy on 870 photos over 10 runs | Lower | Eugene Yan |
| Python-Markdown, a 1,000-link paragraph | 3.96 s → 0.03 s. Found the re-read bottleneck 5/5 | Found it 2/5 | claude.dev |
| Golden Gate Bridge, dawn to night, Blender, mouse and keyboard only | Finished the scene | Thinner on the same prompt | [Announcement](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6), [InvenGlobal](https://www.invenglobal.com/articles/30314/claude-opus-56-and-sonnet-56-bring-sharper-3d-skills-to-game-devs) |
| Continuous zoom from sequoias to atoms, with a scale bar | Scale holds, code only | — | [The Decoder](https://the-decoder.com/anthropic-launches-claude-opus-5-6-and-sonnet-5-6-with-improved-computer-use-and-spatial-reasoning/) |
| 26 letters cross a room in a physics sim, then race | Tyler Nishida | — | [Claude](https://x.com/claudeai/status/2135145195868155910) |

**Claude 3D Builds** (beta, Pro / Max / Ultra, from 21 Dec). Describe an object, refine it in chat, export it to build or print. [TechCrunch](https://techcrunch.com/2026/12/21/anthropic-releases-new-sonnet-and-opus-models-with-enhanced-3d-skills/) reports Unity used a prerelease build for a real-time model of the Montreal office, interiors matching exteriors nearly brick for brick. The Unity quote is also in [InvenGlobal](https://www.invenglobal.com/articles/30314/claude-opus-56-and-sonnet-56-bring-sharper-3d-skills-to-game-devs).

<a id="video"></a>
## Code-built video and 3D

Launch-day posts with video. "Pure code" is the author's wording. Anything with Higgsfield also ran that asset and render pipeline.

- **Factory films with a twist, 8–12 h of code plus 3D software.** Lucas González, from high-level prompts and a "keep improving" loop. [Post](https://x.com/DaLucasGonzalez/status/2135110849840972190)
- **SFO terminals stand up into a mech and stomp.** Simon Willison, after researching terminal diagrams. Physics had to look credible. [HTML](https://static.simonwillison.net/static/2026/sfo-stands-up-opus-5.6/index.html) · [post](https://x.com/simonw/status/2135105522978464079). Same thread: pelicans on bicycles as SVG.
- **Bicycle riding a pelican.** Boyd. [Post](https://x.com/0xBOYD/status/2135162802813984953)
- **Night Train.** Maximilian Haskell. Every carriage is a different world. All Three.js. [Post](https://x.com/SnooptyX/status/2135148967407263746)
- **One dot becomes an eye, a city, a world.** Kamal. [Post](https://x.com/Kamalkkp20/status/2135153020212019644)
- **Galaxy to particles, one zoom.** Adrian Carolli. [Post](https://x.com/icookandcode/status/2135155731359739968)
- **Picture and music from code.** Eric. No footage, no 3D assets, no video generator. [Post](https://x.com/Ericbn09/status/2135120404297687171)
- **Motion design driven by physical objects.** Amir Mušić, using Disney's 12 principles and an After Effects background. [Post](https://x.com/AmirMushich/status/2135153900714160129)
- **Same prompt, one shot, "all from code."** jaimin. [Post](https://x.com/jaimintf/status/2135147743366857013)
- **36-second sneaker ad, one-shot pure code.** Thread knits the upper, the mold slides out, the shoe takes a person's weight. Chetaslua thinks GPT Ada won on taste. The useful counterexample. [Post](https://x.com/chetaslua/status/2135152253741011212)
- **Winter game and trailer in one hour.** Blender + Three.js. [Post](https://x.com/flxrnc/status/2135162447145169323)
- **Drop the designed object into a real-scale scene and move it.** Parker. [Post](https://x.com/TeslaEnthusist/status/2135123977442078995)
- **Server-rack detail.** Milan Jovanović. [Post](https://x.com/mjovanovictech/status/2135163174433546455)

<a id="games"></a>
## Games

- **Squid of the Skies, 2D to 3D.** [Play](https://lucasw-bot.github.io/squid-of-the-skies/3d/) · [repo](https://github.com/LucasW-bot/squid-of-the-skies) · [post](https://x.com/LessPunchable/status/2135163291462938852)
- **Open-world racing, one prompt, ~7 hours.** The world changes between laps: coastal highway at sunset, through a tunnel, into a night city. Unreal + Blender + Higgsfield MCP / GPU. [Post](https://x.com/higgsfield_ai/status/2135155048070230497)
- **Naval combat, ~4 hours.** Weather, projectiles, ships that break. Blender + Unreal + Higgsfield GPUs. [Post](https://x.com/higgsfield_ai/status/2135147331595248015)
- **Playable in 8 hours.** Blender + Python + Higgsfield. [Post](https://x.com/higgsfield_ai/status/2135151626411536883)
- **A runner on 142 million tokens.** Higgsfield MCP. [Post](https://x.com/adilinthewild/status/2135155592172052950)
- **Meta ads agent.** Product in, creatives out, campaign launched, weak ads killed. Muse Video 2 + Higgsfield MCP. The point is the closed loop, not a reported ROAS. [Post](https://x.com/higgsfield/status/2135119059611988100)
- **Santa's Midnight Route.** Claire Vo. 3D Santa tracker with satellites, flights, and city trivia. [Live](https://santa-midnight-route.vercel.app/) · [Lenny's](https://www.lennysnewsletter.com/p/opus-56-sonnet-great-code-bad-ideas)
- **typed.page.** 3D typewriter that sends letters. [Live](https://typed.page/)
- **Alchemy game, 10/10** on the Web Reactiva blind slate. Read a 900-page sitemap, then built 233 elements and 607 recipes in the site's own jargon. Links only to pages that exist. [Write-up](https://www.webreactiva.com/blog/opus-5.6-sonnet-5.6)
- **Alhambra route in 3D, 9/10.** Pulled the plan and terrain from OpenStreetMap. Same slate.

Claire Vo's line on the holiday games (also Ice and Dust Racing, Ninety North, World of Wrapcraft): impressive prototypes, not finished products.

<a id="code"></a>
## Coding and agents

- **TypeScript compiler, rewritten in Rattle.** Theo Browne used Anthropic's new language, then caught the Rust port `tsc-rs` up until he called it the fastest production-ready TypeScript compiler, ahead of tsrs and Bun. [Rattle](https://x.com/theo/status/2135114423237067215) · [tsc-rs](https://x.com/theo/status/2135163612939587815)
- **A Devin clone in one shot, $0.14 a run.** Claire Vo's Shopfloor, on Vercel Sandbox. Also a 12-hour autonomous run, a local session orchestrator (Homeroom), and an overnight platform that went from 967 to 1,235 passing tests. It also rewrote 27 courses without checking in. [Lenny's](https://www.lennysnewsletter.com/p/opus-56-sonnet-great-code-bad-ideas)
- **Security audit.** Web Reactiva: 38 of 40 planted bugs, all six critical, no invented findings. Score 5 → 7. Points off for citing the whole function instead of the line, and for skipping CWEs. [Write-up](https://www.webreactiva.com/blog/opus-5.6-sonnet-5.6)
- **Klarna, nine production investigations replayed blind** at medium effort. Beat Opus 5.5 on all nine, with about a third as many false or unsupported claims, and never contradicted a core finding. Igor Slutskii. [Announcement](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
- **Dishonesty on coding tasks,** Anthropic: 17.3% (Opus 5.5) → 3.3% (Opus 5.6).
- **GitHub Copilot.** Pro+, Max, Business, Enterprise, across VS Code, Visual Studio, Copilot CLI, the cloud agent, JetBrains, Xcode, Eclipse, and others. Early testing: more terminal and multistep tasks than Opus 5.5 in fewer steps; in VS Code, similar quality with fewer tokens. [Changelog](https://blog.github.com/changelog/2026-12-21-claude-opus-5-6-and-claude-sonnet-5-6-in-github-copilot/)
- **Classical ML prototypes,** not LLM pretraining: recommenders, fraud, forecasting, classification, from prep through eval. Anthropic's own testing mentions weather, eye tracking, and image classification. Requests to train an LLM from scratch are redirected to Opus 5.5. [Product page](https://www.anthropic.com/claude/opus)
- **256 strict tools per request,** up from 20. [Hokai](https://hokai.io/hub/models/claude-opus-5.6). Early Viktor testing (Peter Albert, @peter_albert_, 21 Dec 2026) reported stabler autonomy, better design and 3D, and more parallel tool calls.

<a id="cad"></a>
## Drawings, CAD, 3D printing

- **3D-printable mount for a Starlink Mini 2.** Dirty Tesla. Parts, assembly, and an unrequested hard-braking failure test that named the weak point of each part. [Post](https://x.com/DirtyTesLa/status/2135150210573865066)
- **A Rem Koolhaas house from one prompt.** Former architect Russell, inside Claude 3D Builds: model, materials, people, build diagram, structural read. [Post](https://x.com/everydayimruss/status/2135146326849675405)
- **BenchCAD 2.1 with tools: 91.4%** on Anthropic's table. A 65.3% figure for Opus 5.5 is circulating in launch-day commentary; the cell confirmed on the announcement table is the 5.6 number.
- **RoboDojo Sim: 82.2%**, steering a two-arm robot from camera images. Opus 5.5 was 39.4%. [Handy AI](https://handyai.substack.com/p/model-drop-claude-opus-56) and the announcement table.
- **Design bugs in an app.** Announcement: fixed 10 of 11 mismatches in code, some of them two pixels.

<a id="knowledge"></a>
## Finance, law, research

- **Box.** When sources disagree, it does not pick a number and move on. Wind-portfolio settlement: an early-morning hour boundary plus an end-of-day cutoff, flagged every time, with the other reading's total. Clinical-trial travel budget: the per-kilometer rate never says one-way or return, so 5.6 budgets the return trip and shows the assumption; 5.5 headlined one-way. Plant unit-cost rankings come with the driver of each variance. [Box](https://blog.box.com/anthropic-launches-opus-56-and-sonnet-56)
- **Hebbia.** Read a loan agreement and its amendments and caught where filings disagreed with the contract, details Opus 5.5 missed. Summary of an early test shared on LinkedIn. [News](https://www.linkedin.com/news/story/anthropic-rolls-out-upgraded-opus-and-sonnet-models-9128025/)
- **AlphaSense SuperAnalyst, ~5,000 simulated hours.** Read 4.6x as many primary documents as Opus 5.5 with 46% fewer model calls. Won 54% of blind comparisons. Searches per call went from about two to four–six, so extra queries were not duplicates. Found a franchise-line revenue table buried in a broker note, 32% faster, where earlier models kept looking for a filing that did not exist. [AlphaSense](https://www.alpha-sense.com/resources/technical-articles/evaluating-anthropic-claude-5-6/)
- **Law.** Harvey LAB 2.0 Elo 2219, vs 1996 for GPT-6.3 Astra and 1719 for Gemini 4 Neon. Anthropic's table.
- **Healthcare.** HealthBench Professional 76.7%, best on that table.
- **Field indexes.** Design for Online, citing Artificial Analysis on launch day: strategy & operations 1st of 100, finance & accounting 1st of 93, legal 1st of 93, engineering 1st of 90, economics 1st of 93. Early and still moving. [Design for Online](https://designforonline.com/ai-models/anthropic-claude-opus-5-6/)

<a id="computer"></a>
## Computer use

On OSWorld, both new models narrowly beat GPT-6.3 Astra, per [The Decoder](https://the-decoder.com/anthropic-launches-claude-opus-5-6-and-sonnet-5-6-with-improved-computer-use-and-spatial-reasoning/). Computer use ships for Pro / Max / Ultra in the desktop app and Claude Code. Team and Enterprise are beta, owner-enabled.

The official tasks where the mouse is the whole point: the jigsaws, the Blender bridge, the board respins. The playbook's rule: hand over the sketch, photo, or screenshot. Do not describe it.

<a id="bench"></a>
## Benchmarks

Anthropic's launch table. Effort is noted where they noted it. A dash means that cell was empty.

| Eval | Opus 5.6 | Sonnet 5.6 | GPT-6.3 Astra | Gemini 4 Neon | Gemini Helium |
|---|---:|---:|---:|---:|---:|
| FrontierCode 2.0 Main | **57.6%** xhigh | 52.1% xhigh | 44.1% | 46.2% high | 37.0% |
| Terminal-Bench 4.1 | **73.0%** | 67.9% | 67.3% | 65.2% | 60.0% |
| Terminal-Bench-Science 0.1 | **79.3%** | 74.9% | 78.9% | 70.5% | 61.0% |
| Harvey LAB 2.0 Elo | **2219** | 2109 | 1996 | 1719 | — |
| AA Intelligence Index v5.1 | **65** | 59 | 61 | 59 | 55 |
| AutomationBench 1.5 | 63.0% | 50.0% | 45.0% | **71.0%** | 52.0% |
| HealthBench Professional | **76.7%** | 76.1% | 72.0% | 75.1% | — |
| BenchCAD 2.1, with tools | **91.4%** | 82.0% | — | — | — |
| RoboDojo Sim | **82.2%** | 59.6% | 75.5% | 44.2% | — |
| CVE rediscovery (safeguards off, internal) | **91.2%** | 85.6% | — | — | — |
| Computational materials, internal | **56.6** | 45.5 | — | — | — |

Source: [Anthropic](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6). RoboDojo scores are their own runs. CVE rediscovery ran with cyber safeguards off.

Independent evals do not all agree.

- **Vals Index:** 70.03%, 3rd of 39, behind GPT-6.3 Astra (71.74%) and Fable 5.2 (70.35%). First of 71 on ProgramBench (22%) and first on CUA-bench Work (45%). Safeguards refused two RSI tasks (Compression, LM training); those cells are Opus 5.5's scores. Scoring them as zero drops the index to 18.5%. [Vals](https://www.vals.ai/models/anthropic_claude-opus-5-6)
- **Cost.** On the AA index, medium effort (the default) scores 58.9 at $1.58 a task. Opus 5.5's best is 55.1 at $12.22. Max is still expensive: about 199K output tokens a task, close to 4x GPT-6.3 Astra. [Handy AI](https://handyai.substack.com/p/model-drop-claude-opus-56)
- **Not uniformly ahead.** Two professional-knowledge tests still favor older Claude models, and Gemini 4 Neon leads business automation. [OfficeChai](https://officechai.com/ai/claude-opus-5-6-benchmarks-sonnet-5-6-benchmarks/)
- **Web Reactiva's five-task slate:** 8.9, first of 24. Sonnet 5.6 scored 8.0, fifth. [Write-up](https://www.webreactiva.com/blog/opus-5.6-sonnet-5.6)
- Versus Opus 5.5 on Anthropic's own earlier numbers, as cited by [Hokai](https://hokai.io/hub/models/claude-opus-5.6): FrontierCode 47.3% → 57.6%, Terminal-Bench-Science 58.7% → 79.3%.

<a id="where"></a>
## Where it runs, and what it costs

- Claude apps: Pro, Max, Ultra, Team. Enterprise if the org turns it on. The free-plan default is **Sonnet 5.6**, not Opus.
- API id `claude-opus-5-6`, plus AWS Bedrock, Google Cloud, and Microsoft Foundry.
- Claude Duet, GitHub Copilot, Claude Code.
- Computer use: Pro / Max / Ultra in the desktop app and Claude Code. Team / Enterprise in beta.
- 3D Builds: Pro / Max / Ultra beta.
- Holiday: usage limits up to 2x on eligible paid plans, 21 Dec 2026 through 3 Jan 2027, 16:00 PT.
- Retention: without enterprise zero-data retention, the platform default is on the order of 30 days. In Copilot, Opus 5.6 needs retention for Anthropic's safety classifiers; ZDR is limited to eligible enterprises. [GitHub](https://blog.github.com/changelog/2026-12-21-claude-opus-5-6-and-claude-sonnet-5-6-in-github-copilot/)
- Thinking cannot be disabled.

Partner posts: [AWS](https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/) · [Microsoft Foundry](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/claude-opus-5-6-and-claude-sonnet-5-6-now-available-in-microsoft-foundry/4583401) · [GitHub Copilot](https://blog.github.com/changelog/2026-12-21-claude-opus-5-6-and-claude-sonnet-5-6-in-github-copilot/)

<a id="prompts"></a>
## How to aim it

Repeated in [Getting the most out of Opus 5.6](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/).

1. Give it the job Opus 5.5 could not finish, plus a way to score the result.
2. Pass the sketch, photo, or screenshot. Do not narrate it.
3. The best public outputs were iterative. If a person will see it, ask for another pass.
4. Define a good outcome and a score. Leave the method open. The chess engine was told the rules and the match, not "train a neural net."
5. It checks more by default, so runs get longer. Say how much testing you want.
6. Overnight runs need a clock, a spend cap, and an evidence bar (a tested pull request, and a list of what is still open). Claire Vo's example: 12 hours, $15.
7. Drawings, a mouse, 3D, and open problems with a score: Opus. Repeated cheaper jobs: Sonnet 5.6 at half the token price often takes them. On vision and spatial work, claude.dev still starts with 5.6 even against Fable 5.2.

<a id="caveats"></a>
## What to discount

- **Taste is a separate axis.** Claire Vo: great code, bad taste. Chetaslua's sneaker spot is the same argument with a clip. If you need a look, pass reference frames and split the critique into its own turn.
- **Not first at business automation.** AutomationBench 1.5: Gemini 4 Neon 71, Opus 5.6 63.
- **Max effort is expensive.** Output tokens per task jump. Medium is the default.
- **Safeguards redirect or block topics.** Biology (weapons-level blocked, else sent to an older Opus or Sonnet), offensive cyber, LLM pretraining, cryptography and adjacent math, harmful images. Life sciences and defensive security can apply for fewer blocks. Harmless prompts may be refused early, which Anthropic said it would loosen. Covered by [Reuters](https://www.reuters.com/technology/anthropic-launches-claude-56-models-with-tighter-safeguards-2026-12-21/) and [ZDNET](https://www.zdnet.com/innovation/anthropic-launches-opus-5-6-and-sonnet-5-6-despite-6-week-slowdown/). Biology safeguards are part of why the release slipped. The constitution was updated the same day.
- **November "maybe Opus 5.6" clips are not in this list.**
- **Higgsfield game videos are not pure code.** MCP, Blender, Unreal, and a GPU harness are in the loop. "One prompt, several hours, a game pipeline" is still the claim that holds.
- Audio input is not a advertised strength.

<a id="reading"></a>
## Reading

- [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
- [Claude Opus product page](https://www.anthropic.com/claude/opus)
- [Getting the most out of Opus 5.6](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/) — Addy Osmani
- [TechCrunch](https://techcrunch.com/2026/12/21/anthropic-releases-new-sonnet-and-opus-models-with-enhanced-3d-skills/)
- [Reuters](https://www.reuters.com/technology/anthropic-launches-claude-56-models-with-tighter-safeguards-2026-12-21/)
- [The Decoder](https://the-decoder.com/anthropic-launches-claude-opus-5-6-and-sonnet-5-6-with-improved-computer-use-and-spatial-reasoning/)
- [ZDNET](https://www.zdnet.com/innovation/anthropic-launches-opus-5-6-and-sonnet-5-6-despite-6-week-slowdown/)
- [9to5Mac](https://9to5mac.com/2026/12/21/claude-opus-5-6-sonnet-5-6/)
- [Impress Watch](https://forest.watch.impress.co.jp/docs/news/2166715.html)
- [Handy AI model drop](https://handyai.substack.com/p/model-drop-claude-opus-56)
- [Lenny's / Claire Vo](https://www.lennysnewsletter.com/p/opus-56-sonnet-great-code-bad-ideas)
- [YouTube: We Tested Opus 5.6](https://www.youtube.com/watch?v=xScUdrBRN5I)
- [Box](https://blog.box.com/anthropic-launches-opus-56-and-sonnet-56)
- [AlphaSense](https://www.alpha-sense.com/resources/technical-articles/evaluating-anthropic-claude-5-6/)
- [Vals AI](https://www.vals.ai/models/anthropic_claude-opus-5-6)
- [InvenGlobal on the Unity office](https://www.invenglobal.com/articles/30314/claude-opus-56-and-sonnet-56-bring-sharper-3d-skills-to-game-devs)

<a id="lists"></a>
## Other lists

These include pre-release clips whose model label is the creator's claim. Kept separate on purpose.

- [cheercheung/awesome-opus-5-6-video-and-3d-games](https://github.com/cheercheung/awesome-opus-5-6-video-and-3d-games) — about 90 video and 3D-game cases, EvoLink
- [BeatAPI/awesome-opus-5-6-videos](https://github.com/BeatAPI/awesome-opus-5-6-videos) — community videos, marked unconfirmed
- [dataelement/awesome-opus-5.6](https://github.com/dataelement/awesome-opus-5.6) — things you can open
- [huntingrin/opus56-works-archive](https://github.com/huntingrin/opus56-works-archive) — pre-release X archive

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Link, creator, UTC date, what was built, stack, and whether a number is official or a claim.

The text of this list is [CC0](https://creativecommons.org/publicdomain/zero/1.0/). Demos and articles stay with their authors.

Scope: the Anthropic announcement, claude.dev, major tech press, customer technical posts, and X posts with video from 21–22 December 2026. Not every reply under those posts.
