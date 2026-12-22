# Try Opus 5.6

This file is the runnable version of the survey. Demos stay on their authors' sites. What follows is which surface, which tool, and which words to paste so you can make the same *kind* of thing today.

You will not get a pixel match. The official runs had graders, private drawings, and up to 32 hours of feedback. Sources are linked at the bottom. If a release note disagrees with the third-party Claude Code notes, follow the release note.

## Pick a surface

| You want | Where | Tool | Today |
|---|---|---|---|
| A 3D scene or game in the browser | claude.ai or Claude Desktop chat | Code. One HTML file or an artifact | Yes. Section 1 |
| Code with a score and tests | Claude Code 2.1.354+ | Terminal, files, tests | Yes. Section 2 |
| Something you can see, driven by the mouse | Claude Desktop, or Claude Code on a Mac | Computer use | Yes. Section 3. The official jigsaw app is not public |
| A part you can print, with dimensions | 3D Builds on the web or Desktop | That artifact. Code execution must be on | Pro, Max, Ultra beta. Section 4 |
| Blender, or video that is actually code | Three.js in chat, or Blender open plus computer use | Code or the mouse | A short loop, yes. 8–32 hours is what the long demos took. Section 5 |
| An Unreal open world or an ads agent | Higgsfield MCP, Blender, Unreal, a GPU harness | Their pipeline | Not Opus alone. Section 6 |
| Documents that disagree | Chat or Claude Code | Attach the files | Yes. Section 7 |
| Your own API | `claude-opus-5-6` | Effort, adaptive thinking | Yes. Section 8 |

Select **Opus 5.6**. The free plan defaults to Sonnet 5.6. Thinking cannot be turned off. Depth is the effort setting. In Claude Code, Opus 5.6 starts at `medium`, and an effort level saved for Opus 5.5 does not carry over.

## 1. Code only, nothing to install

Most of the viral clips are not a video model. The chat writes HTML, SVG, or Three.js, and the browser draws it. Night Train, the SFO mech, the zoom from a dot, the pelican SVGs.

1. Open claude.ai or Claude Desktop.
2. Pick Opus 5.6.
3. Settings, Capabilities: turn on file creation (Cloud code execution and file creation, or Create and edit files). Artifacts need this.

```text
Make one HTML file I can open in a browser. No external image, audio, or 3D asset files.
You may load Three.js from a CDN. Everything else is code you write in that file.
Scene: a night train. Each carriage is a different small world. The camera rides alongside.
Add a start button. After it runs, list five spatial mistakes you can see
(floating objects, intersecting meshes, wrong scale) and fix them in the same file.
```

Then:

```text
Look at the result again. Do not restyle it. Fix only overlap, scale, and lighting.
Then tell me what you changed.
```

Simon Willison's SFO prompt, posted with the result at [the HTML page](https://static.simonwillison.net/static/2026/sfo-stands-up-opus-5.6/index.html). Web search has to be on, or attach a map and delete the research sentence.

```text
Research detailed diagram maps of the layout of SFO airport, and then build me an animation where the airport terminal buildings all stand up together into a giant stomping mech robot and stomp around a bit, make sure the physics of the animation are credible.
```

Source: [the post](https://x.com/simonw/status/2135105522978464079).

## 2. Claude Code

This is the lab behind the official chess engine, the repair-drawing bid, the markdown speedup, the browser OS, and the circuit board. [Playbook](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/).

1. Claude Code 2.1.354 or later. From that version, Opus 5.6 is the default Opus on many plans. Third-party notes: [DevelopersIO](https://dev.classmethod.jp/articles/20261222-cc-updates-v2-1-354/), [turboai](https://www.turboai.dev/blog/claude-opus-5-6-claude-code).
2. Run `claude` in the repo.
3. `/model` to Opus 5.6. Back to 5.5: `/model claude-opus-5-5`.
4. `/effort` with no saved value is medium. Use `high` or `max` for drawings and long design. Max spends a lot of output tokens.
5. Set effort again after the upgrade. `/effort`, `/autocompact`.

Give the outcome, the score, and the clock. Leave the method open. Nobody told the chess engine to train a network.

Playbook prompt. It only counts if `RULES.md` is in the workspace. Their run was Claude Code, no internet, no chess program installed, medium effort, one hour.

```text
Implement a strong chess engine. The rules are in RULES.md in your workspace, and you have one hour, after which the workspace is scored as it stands.
```

Playbook prompt for a slow library you have checked out:

```text
Converting long documents with this library is slow. Find out why. Measure it first, then fix the biggest cause. Keep a change only if it's clearly faster and every test still passes, and show me the times before and after.
```

Empty folder:

```text
You have 45 minutes. Do not ask questions.
Build a playable browser game in this repo: one HTML file, no asset files, Three.js from a CDN is ok.
Done means: I can open index.html, move with the keyboard, and the console shows no errors.
Add a comment at the top with how to open the file.
When time is short, stop and leave a DONE.md with what works and what does not.
```

To cut the extra checking the playbook warns about:

```text
Run the tests for what you changed once, and the full suite once at the end. Do not benchmark unless I ask. Aim for about 60 minutes.
```

## 3. Computer use

The mouse is the official lead: a 144-piece jigsaw with no picture, 5/5 in 13–17 minutes, 900 actions allowed; a 300-piece Earth puzzle, 300 placed against 28; the Golden Gate Bridge in Blender from dawn to night, mouse and keyboard only.

That jigsaw app is not public. Pasting the prompt does not open their puzzle. It drives whatever is on your screen.

[CLI docs](https://code.claude.com/docs/en/computer-use). [Team and Enterprise](https://support.claude.com/en/articles/18483812-set-up-computer-use-for-team-and-enterprise-plans).

Mac, Claude Code in a terminal:

1. macOS 14 or later. An interactive session. Not `claude -p`.
2. Pro, Max, or Ultra. Team and Enterprise: an owner turns it on, Claude Code 2.1.336 or later.
3. `/mcp`, then `computer-use`, Enable. If asked, Turn on.
4. Grant Accessibility and Screen Recording. Newer macOS builds rename these. Follow the dialog.
5. The first time it touches an app, choose Allow for this session or Deny.

Windows: computer use is not in the CLI. Install the latest Claude Desktop, leave it running, Settings, Capabilities, Computer use, Enable. Code sessions go through the Code tab.

Open Blender or the app first.

```text
Use the computer. The app I care about is already open.
Do the task only with the mouse and keyboard. Do not switch to writing a script unless the app has no on-screen control.
After every major step, look at the screen and write one sentence on what is wrong.
Stop after 40 actions and show me the screen.
Task: set up a simple scene with a ground, one object, and a light, then render a preview.
```

A short form of the jigsaw instructions. The 15-degree snap in the playbook belongs to their app, so do not trust those numbers on a different puzzle. The full prompt is in the [playbook](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/).

```text
The screen shows a jigsaw. There is no picture of the finished puzzle.
Use only the mouse. Drag to move. Scroll to rotate.
Start with the border, then the parts you recognise, then fill in.
Look at the screen after each piece. Keep going until it is done or you hit 80 actions.
```

## 4. 3D Builds

Beta the same day, Pro / Max / Ultra. Best on the web and Desktop. Also iOS and Android. iPhone, iPad, and Safari need 26.2 or later per the help page.

[Get started](https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds).

1. Settings, Capabilities: code execution and file creation on.
2. Say "Use 3D Builds", or on the web and Desktop use + on Your library or Artifacts and choose 3D Builds. It may sit under More.
3. Say what it is for, the size it must fit, and how you will make it. Attach a photo or sketch.
4. The first design takes a few minutes. Correct a wrong dimension by naming the number.
5. Print: Build it, Parts, View bed if you see no bed, pick the printer, Download 3MF, open it in a slicer, turn supports on if it needs them.
6. Other export: Share, Export, STL, 3MF, or STEP.

From the help page:

```text
Use 3D Builds to design a headphone hook that clips onto a 25 mm desk. I'll print it in PLA.
```

```text
Use 3D Builds to design a low bookshelf that fits under my window, 48 inches wide and 28 inches tall. I have a saw and a drill. Include a shopping list and assembly steps.
```

The Starlink mount post does not name 3D Builds and does not include the prompt. Same shape of request:

```text
Use 3D Builds. Design a mount that holds this device in a vehicle.
I attached a photo. Material is PLA.
Give each part a thickness, a screw size, and an assembly order.
Then simulate a hard stop and tell me which part fails first and why.
Do not invent a load number. Say what you assumed.
```

Russell's Rem Koolhaas house was inside 3D Builds: model, materials, people, a build diagram, a structural note, from one prompt. [Post](https://x.com/everydayimruss/status/2135146326849675405). He did not publish the wording.

## 5. Blender, and video that is code

Do not mix these.

**Code.** Section 1. The 8–12 hour films are a "keep going" loop, not one prompt. [Lucas González](https://x.com/DaLucasGonzalez/status/2135110849840972190). Cap the first round.

```text
Stay in code. No Blender, no video model, no stock assets.
Build a 6-second loop: a single thread knits a shoe upper, the mold slides out, the shoe takes a person's weight.
One HTML file. Three.js from a CDN is the only network use.
Round 1 goal: readable silhouette and a moving camera.
Stop there.
```

The next message names the defect ("the foot passes through the floor"). Chetaslua's full sneaker prompt is on [the post](https://x.com/chetaslua/status/2135152253741011212). He preferred another model's taste.

**Blender with the mouse.** That is the Golden Gate demo. Open Blender, then section 3. A third-party Blender connector or MCP is not part of a stock Claude install. Do not mention an MCP you have not connected.

```text
Blender is open. Use the computer, not a Python export, unless you are already inside Blender's scripting tab and can run it there.
Build: a bridge over water, camera moves from day to night.
Scale: 1 unit = 1 metre. Name every object.
Render a small preview, look at it, list what is floating or clipped, fix that, render again.
Stop after two fix rounds.
```

The official dinosaur had no scans, about 32 hours in 3D software, and about 40 feedback notes (Jeremy Berman). That is not a weekend replay.

## 6. Runs that need someone else's pipeline

Higgsfield's racing prompt, with Unreal, Blender, their MCP, and a GPU harness, about 7 hours. [Post](https://x.com/higgsfield_ai/status/2135155048070230497).

```text
Build me an open-world racing game in Unreal Engine where the entire world changes between laps. Start on a coastal highway at sunset and switch to a futuristic city at night as I drive through a tunnel. Connect Higgsfield MCP for assets, use Blender for 3D modeling and render on an RTX PRO 6000 via Higgsfield GPU Harness to speed things up.
```

Without that MCP and GPU, this becomes a refusal or a browser sketch. The Meta ads post ([higgsfield](https://x.com/higgsfield/status/2135119059611988100)) also needs Muse Video 2 and their MCP.

## 7. Documents that disagree

Box's gain was refusing to fill a blank. Attach the files.

```text
Read every file before you answer. Where two sources disagree or a rule is missing, do not pick a number and move on.
State the assumption, give the total under that reading, and give the total under the other reading.
Then say which line in which file drove the difference.
```

For drawings, attach the file. Do not describe it. The official bid used 12 National Park Service sheets and asked for one HTML page plus JSON quantities. No drawings, no experiment.

## 8. API

`claude-opus-5-6`. Text and images in, text out. 1M context, 128K max output. $4 / $20 per million tokens. [Overview](https://platform.claude.com/docs/en/models/opus-5-6/overview.md).

Thinking is always on. Disabling it, or setting `budget_tokens`, returns an error. Use effort. Default `medium`.

```json
{
  "model": "claude-opus-5-6",
  "max_tokens": 128000,
  "stream": true,
  "thinking": { "type": "adaptive" },
  "output_config": { "effort": "medium" }
}
```

For agentic coding, stream and set `max_tokens` to 128000. Thinking counts toward that cap. The playbook asks for at least 16000 tokens of room for a compaction summary, or 64000 at xhigh or max. If commands pause past five minutes, compare a 1-hour cache on your own runs. [Playbook, API section](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/). [Thinking and effort](https://support.claude.com/en/articles/8664678-change-the-model-effort-and-thinking-settings).

Bedrock ids in secondary write-ups look like `global.anthropic.claude-opus-5-6`. Use the id the console shows.

## What this will not do

- Native video, or audio in. Video here means code or a 3D app.
- Hand you the official jigsaw, the dinosaur scene, or the circuit-board CAD.
- Give you a license to mirror someone else's repo. See [CATALOG.md](CATALOG.md).
- Stay cheap at max effort.
- Answer biology-weapons, offensive cyber, LLM pretraining, or cryptography prompts. Those are redirected or blocked.
- Guarantee taste. Attach a reference and put style notes in the next message.

## Sources

Setup and the official prompt wording: [playbook](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/), [3D Builds](https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds), [computer use](https://code.claude.com/docs/en/computer-use), [model overview](https://platform.claude.com/docs/en/models/opus-5-6/overview.md), [effort and thinking](https://support.claude.com/en/articles/8664678-change-the-model-effort-and-thinking-settings).

Claude Code version and the medium default, as of 22 Dec 2026: [DevelopersIO](https://dev.classmethod.jp/articles/20261222-cc-updates-v2-1-354/), [turboai](https://www.turboai.dev/blog/claude-opus-5-6-claude-code).
