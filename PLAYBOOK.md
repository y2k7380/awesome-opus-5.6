# 바로 해보는 Opus 5.6

남이 올린 영상을 저장소에 담지 않는다. 이 글은 **어느 화면에서, 어떤 도구로, 어떤 문장으로** 돌렸는지를 모아, 오늘 같은 종류의 결과를 직접 만들기 위한 것이다.

같은 문장을 넣어도 영상과 똑같이 나오지는 않는다. 공식 데모는 채점기, 도면, 32시간, 피드백 수십 번이 붙어 있다. 아래는 그 환경을 집에서도 열 수 있게 줄인 것이다.

조사: 2026-12-22. 설정 화면 이름은 그 주 문서 기준이라 앱 업데이트 뒤 달라질 수 있다.

## 한 장으로 고르기

| 만들고 싶은 것 | 어디 | 도구 | 오늘 가능한가 |
|---|---|---|---|
| 브라우저에서 도는 3D, 게임, 한 장짜리 페이지 | claude.ai 또는 Claude Desktop 채팅 | 코드. 아티팩트 또는 HTML 한 파일 | 된다. 아래 1번 |
| 테스트와 점수가 있는 코딩 | Claude Code 2.1.354 이상 | 터미널, 파일, 테스트 | 된다. 아래 2번 |
| 화면에 보이는 앱을 마우스로 | Claude Desktop, 또는 Mac의 Claude Code | computer use | 된다. 아래 3번. 공식 직소 앱은 비공개 |
| 프린트할 부품, 가구, 치수가 있는 물건 | claude.ai / Desktop의 3D Builds | 그 아티팩트. 코드 실행 필요 | Pro / Max / Ultra 베타. 아래 4번 |
| Blender 장면, 코드로 뽑는 영상 | 코드로 Three.js, 또는 Blender를 연 뒤 computer use | 코드 또는 마우스 | 짧은 것은 된다. 8–32시간은 공식·커뮤니티 런타임. 아래 5번 |
| Unreal 오픈월드, Meta 광고 자동 집행 | Higgsfield MCP, Blender, Unreal, GPU | 외부 파이프라인 | Opus만으로는 안 된다. 아래 6번 |
| 계약·표·도면이 서로 다를 때 | 채팅 또는 Claude Code | 파일을 통째로 첨부 | 된다. 아래 7번 |
| 자기 API | `claude-opus-5-6` | effort, adaptive thinking | 된다. 아래 8번 |

모델은 **Opus 5.6**. 무료 기본값은 Sonnet 5.6이라 채팅이면 모델 선택에서 Opus를 골라야 한다. thinking은 끌 수 없다. 깊이 조절은 effort다. Claude Code에서 Opus 5.6의 시작값은 `medium`이고, 5.5에 저장해 둔 effort는 넘어오지 않는다.

## 1. 코드만으로, 설치 없이

커뮤니티 영상의 대부분(Night Train, SFO 메카, 한 점에서의 줌, 펠리컨 SVG)은 비디오 모델이 아니다. 채팅이 HTML, SVG, Three.js를 쓰고, 브라우저가 그린다.

준비:

1. [claude.ai](https://claude.ai) 또는 Claude Desktop.
2. 모델 Opus 5.6.
3. Settings → Capabilities에서 파일 만들기(Cloud code execution and file creation, 화면이 바뀌었으면 Create and edit files)를 켠다. 아티팩트가 필요하면 이게 꺼져 있으면 안 된다.

바로 붙여 넣는 문장:

```text
Make one HTML file I can open in a browser. No external image, audio, or 3D asset files.
You may load Three.js from a CDN. Everything else is code you write in that file.
Scene: a night train. Each carriage is a different small world. The camera rides alongside.
Add a start button. After it runs, list five spatial mistakes you can see
(floating objects, intersecting meshes, wrong scale) and fix them in the same file.
```

한 번 더:

```text
Look at the result again. Do not restyle it. Fix only overlap, scale, and lighting.
Then tell me what you changed.
```

SFO 메카는 Simon Willison이 채팅에 넣은 문장이 공개돼 있다. 결과 HTML은 [그 페이지](https://static.simonwillison.net/static/2026/sfo-stands-up-opus-5.6/index.html)에만 있고, 이 저장소로 복사하지 않았다.

```text
Research detailed diagram maps of the layout of SFO airport, and then build me an animation where the airport terminal buildings all stand up together into a giant stomping mech robot and stomp around a bit, make sure the physics of the animation are credible.
```

출처: [게시](https://x.com/simonw/status/2135105522978464079). 공항 도면을 웹에서 찾는 단계가 있으므로, 채팅에 웹 검색이 켜져 있어야 한다. 끄면 “첨부한 도면만 써라”로 바꾼다.

## 2. Claude Code

공식 플레이북의 체스, 도면 입찰, 마크다운 속도, 브라우저 OS, 기판은 이 환경이다. [claude.dev 글](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/).

준비:

1. Claude Code를 2.1.354 이상으로. 그 버전부터 Opus 5.6이 많은 플랜의 기본 Opus다. 확인은 세 번째 글 [DevelopersIO](https://dev.classmethod.jp/articles/20261222-cc-updates-v2-1-354/)와 [turboai 정리](https://www.turboai.dev/blog/claude-opus-5-6-claude-code)를 본다. 제품 기본값이라 릴리스 노트와 어긋나면 릴리스 노트가 맞다.
2. 저장소 안에서 `claude`.
3. `/model` 에서 Opus 5.6. 돌아가려면 `/model claude-opus-5-5`.
4. `/effort` 는 비우면 medium. 도면·기판·긴 설계만 `high` 또는 `max`. max는 태스크당 출력 토큰이 크게 는다.
5. 5.5용으로 저장한 effort는 다시 지정한다. `/effort`, `/autocompact`.

패턴은 항상 같다. 목표, 채점, 시간. 방법은 비운다. “신경망을 써라”라고 적지 않았는데 체스 엔진이 자체 대국으로 작은 망을 학습했다.

공식 문장을 그대로 쓰려면 규칙 파일이 필요하다. 플레이북에 나온 체스 문장:

```text
Implement a strong chess engine. The rules are in RULES.md in your workspace, and you have one hour, after which the workspace is scored as it stands.
```

당시 조건: Claude Code, 인터넷 없음, 체스 프로그램 설치 없음, medium, 1시간. 100국 대국은 그 다음 채점이다. RULES.md가 없으면 그 실험이 아니다.

마크다운 속도도 플레이북 문장이다. 느린 라이브러리를 체크아웃한 뒤에서만 의미가 있다.

```text
Converting long documents with this library is slow. Find out why. Measure it first, then fix the biggest cause. Keep a change only if it's clearly faster and every test still passes, and show me the times before and after.
```

빈 폴더에서 바로 쓰는 문장:

```text
You have 45 minutes. Do not ask questions.
Build a playable browser game in this repo: one HTML file, no asset files, Three.js from a CDN is ok.
Done means: I can open index.html, move with the keyboard, and the console shows no errors.
Write a check.sh that starts a local server is not required. Instead add a comment at the top with how to open the file.
Run nothing that needs a network except the CDN note.
When time is short, stop and leave a DONE.md with what works and what does not.
```

검사를 줄이려면 같은 세션에 이렇게 적는다. 플레이북이 말하는 그대로다. 기본은 검사를 더 하고, 그게 시간을 먹는다.

```text
Run the tests for what you changed once, and the full suite once at the end. Do not benchmark unless I ask. Aim for about 60 minutes.
```

## 3. Computer use

마우스가 본체인 공식 과제다. 그림 없는 144피스 직소는 5/5, 13–17분, 최대 900동작. 300피스 지구 퍼즐은 300개를 놓고 Opus 5.5는 28개. Blender로 금문교를 새벽에서 밤까지 만든 것도 마우스와 키보드뿐이었다.

그 직소 **앱은 공개돼 있지 않다.** 프롬프트만 따라 하면 당신 화면의 다른 퍼즐이 돌아간다. 동작 규칙(드래그, 스크롤 15도, 자석 스냅)은 Anthropic이 그 앱에 맞춰 적은 것이다.

켜는 법. [Claude Code 문서](https://code.claude.com/docs/en/computer-use), [도움말](https://support.claude.com/en/articles/18483812-set-up-computer-use-for-team-and-enterprise-plans).

Mac, 터미널의 Claude Code:

1. macOS 14 이상. 대화형 세션. 비대화형 `-p`에서는 안 된다.
2. Pro, Max, Ultra. Team / Enterprise는 오너가 조직 설정에서 켜야 하고, Claude Code 2.1.336 이상.
3. `/mcp` → `computer-use` → Enable. 물으면 Turn on.
4. 손쉬운 사용(Accessibility)과 화면 기록(Screen Recording). 문서에 적힌 더 새 macOS는 권한 이름이 다를 수 있다.
5. 앱을 처음 만지면 Allow for this session / Deny.

Windows:

1. CLI에는 computer use가 없다.
2. Claude Desktop을 최신으로 두고 켜 둔다.
3. Settings → Capabilities → Computer use → Enable.
4. 코드 작업은 Desktop의 Code 탭.

Desktop이 Mac이어도 채팅에서 쓰려면 같은 토글이다. 화면이 잠겨 있으면 못 본다.

바로 해보는 문장. Blender나 다른 앱을 먼저 열어 둔다.

```text
Use the computer. The app I care about is already open.
Do the task only with the mouse and keyboard. Do not switch to writing a script unless the app has no on-screen control.
After every major step, look at the screen and write one sentence on what is wrong.
Stop after 40 actions and show me the screen.
Task: set up a simple scene with a ground, one object, and a light, then render a preview.
```

직소 실험의 문장 구조만 빌려 온 짧은 형. 동작 숫자는 그 앱 기준이므로 다른 퍼즐에 그대로 믿지 말 것.

```text
The screen shows a jigsaw. There is no picture of the finished puzzle.
Use only the mouse. Drag to move. Scroll to rotate.
Start with the border, then the parts you recognise, then fill in.
Look at the screen after each piece. Keep going until it is done or you hit 80 actions.
```

출처 문장 전문은 [플레이북](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/)에 있다. 900동작·15도·자석 규칙은 거기 있다.

## 4. 3D Builds

같은 날 베타. Pro / Max / Ultra. 웹과 Desktop이 잘 되고, iOS·Android도 된다. iPhone, iPad, Safari는 26.2 이상이라는 도움말.

[시작 글](https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds).

1. Settings → Capabilities에서 코드 실행·파일 만들기(Create and edit files)를 켠다.
2. 채팅에 “Use 3D Builds”를 쓰거나, 웹·Desktop에서 라이브러리 또는 Artifacts의 + → 3D Builds.
3. 용도, 맞아야 하는 치수, 만드는 방법(PLA 프린터, 톱, 드릴)을 적는다. 사진이나 스케치를 붙인다.
4. 첫 안은 몇 분. 틀린 치수는 그 숫자만 집어 다시 말한다.
5. 프린트: Build it → 프린트 베드가 안 보이면 Parts → View bed → 프린터 선택 → Download 3MF → 슬라이서에서 지지대 확인.
6. 그 외 내보내기: Share → Export → STL, 3MF, STEP.

도움말에 있는 문장:

```text
Use 3D Builds to design a headphone hook that clips onto a 25 mm desk. I'll print it in PLA.
```

```text
Use 3D Builds to design a low bookshelf that fits under my window, 48 inches wide and 28 inches tall. I have a saw and a drill. Include a shopping list and assembly steps.
```

Starlink 마운트처럼 깨지는 곳까지 보려면, 작성자가 프롬프트를 올리진 않았다. 같은 날 기능을 쓰는 문장:

```text
Use 3D Builds. Design a mount that holds this device in a vehicle.
I attached a photo. Material is PLA.
Give each part a thickness, a screw size, and an assembly order.
Then simulate a hard stop and tell me which part fails first and why.
Do not invent a load number. Say what you assumed.
```

Russell의 주택은 3D Builds 안에서 한 번의 요청으로 모델, 재료, 사람, 구축 순서, 구조 메모를 만들었다고 했다. [게시](https://x.com/everydayimruss/status/2135146326849675405). 문장 전문은 없다. 용도·치수·만드는 방법을 적는 위 형식이 그 경로다.

## 5. Blender와 코드 영상

두 길이 있다. 섞지 말 것.

**코드.** Three.js나 셰이더. 1번의 문장. 커뮤니티의 8–12시간 영상은 “계속 고쳐라”를 반복한 것이다. Lucas González [게시](https://x.com/DaLucasGonzalez/status/2135110849840972190). 한 번에 12시간을 주지 말고, 장면을 고정한 뒤 라운드를 나눈다.

```text
Stay in code. No Blender, no video model, no stock assets.
Build a 6-second loop: a single thread knits a shoe upper, the mold slides out, the shoe takes a person's weight.
One HTML file. Three.js from a CDN is the only network use.
Round 1 goal: readable silhouette and a moving camera.
Stop there.
```

그 다음 메시지에만 “조명을 고쳐라”, “발이 바닥을 통과한다”처럼 잘못된 것을 숫자로 적는다. Chetaslua의 운동화 문장은 [게시](https://x.com/chetaslua/status/2135152253741011212)에 있고, 본인은 취향에서 다른 모델이 더 나았다고 했다.

**Blender를 마우스로.** 공식 금문교는 이렇게 했다. Blender를 열어 3번의 computer use를 켠다. 서드파티가 적은 Blender 커넥터·MCP는 Anthropic 기본 설치가 아니다. 그 앱을 쓰지 않으면 프롬프트에 MCP가 있다고 적지 않는다.

```text
Blender is open. Use the computer, not a Python export, unless you are already inside Blender's scripting tab and can run it there.
Build: a bridge over water, camera moves from day to night.
Scale: 1 unit = 1 metre. Name every object.
Render a small preview, look at it, list what is floating or clipped, fix that, render again.
Stop after two fix rounds.
```

공식 공룡은 외부 스캔 없이 3D 소프트웨어로 약 32시간, 피드백 노트 약 40개. Jeremy Berman. 주말에 그대로 재현하는 일정이 아니다.

## 6. 외부 파이프라인이 있어야 하는 것

Higgsfield가 올린 레이싱은 한 문장으로 시작했다. 스택은 그들이 적었다. Unreal, Blender, Higgsfield MCP, RTX급 GPU 하네스, 약 7시간. [게시](https://x.com/higgsfield_ai/status/2135155048070230497).

```text
Build me an open-world racing game in Unreal Engine where the entire world changes between laps. Start on a coastal highway at sunset and switch to a futuristic city at night as I drive through a tunnel. Connect Higgsfield MCP for assets, use Blender for 3D modeling and render on an RTX PRO 6000 via Higgsfield GPU Harness to speed things up.
```

MCP와 GPU가 없으면 이 문장은 거절되거나 브라우저 흉내로 끝난다. Meta 광고 게시([higgsfield](https://x.com/higgsfield/status/2135119059611988100))도 Muse Video 2와 그 MCP가 있어야 캠페인까지 닫는다.

## 7. 문서가 서로 다를 때

Box가 보여 준 차이는 모델을 바꾼 것이 아니라, 빈칸을 메우지 못하게 한 것이다. 파일을 첨부하고:

```text
Read every file before you answer. Where two sources disagree or a rule is missing, do not pick a number and move on.
State the assumption, give the total under that reading, and give the total under the other reading.
Then say which line in which file drove the difference.
```

도면이면 사진을 설명하지 말고 파일을 붙인다. 공식 건물 입찰은 국립공원청 도면 12장을 주고, 돌릴 수 있는 HTML 한 장과 수량이 들어 있는 JSON을 요구했다. 도면 파일이 없으면 그 실험이 아니다.

## 8. API

모델 id `claude-opus-5-6`. 입력 글과 이미지, 출력 글. 컨텍스트 1M, 출력 최대 128K. 가격은 1M당 입력 $4, 출력 $20. [모델 개요](https://platform.claude.com/docs/en/models/opus-5-6/overview.md).

thinking은 항상 켜져 있다. `thinking`을 끄거나 `budget_tokens`로 예산을 박으면 에러다. effort로 조절한다. 기본은 `medium`.

```json
{
  "model": "claude-opus-5-6",
  "max_tokens": 128000,
  "stream": true,
  "thinking": { "type": "adaptive" },
  "output_config": { "effort": "medium" }
}
```

에이전트 코딩은 `max_tokens` 128000과 스트리밍. 생각 토큰도 그 한도에 든다. 컴팩션 요약은 최소 16000, xhigh나 max면 64000을 플레이북이 권한다. 5분 넘게 테스트로 멈추면 1시간 캐시를 비교해 보라고 했다. 자세한 표는 [플레이북의 API 절](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/)과 [도움말의 thinking](https://support.claude.com/en/articles/8664678-change-the-model-effort-and-thinking-settings).

Bedrock id는 글마다 `global.anthropic.claude-opus-5-6`처럼 적혀 있다. 콘솔에 있는 id를 쓴다.

## 안 되는 것

- 네이티브 영상·음성 입력. 영상은 코드나 3D 앱이다.
- 공식 직소, 공룡 장면 파일, 기판 CAD의 재배포. 없다.
- 라이선스 없는 게임 저장소를 여기 포크하는 일. [CATALOG.md](CATALOG.md).
- max를 기본으로 켜 두는 일. 비싸다.
- 생물 무기, 공격적 사이버, LLM 사전학습, 암호·인접 수학. 다른 모델로 넘어가거나 막힌다.
- 취향. 코드가 맞아도 못생길 수 있다. 레퍼런스 이미지를 붙이고, 스타일 수정은 다음 메시지로 나눈다.

## 출처

설정과 공식 문장: [플레이북](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/), [3D Builds](https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds), [computer use](https://code.claude.com/docs/en/computer-use), [모델 개요](https://platform.claude.com/docs/en/models/opus-5-6/overview.md), [effort·thinking](https://support.claude.com/en/articles/8664678-change-the-model-effort-and-thinking-settings).

Claude Code 버전·effort 기본값은 2026-12-22의 [DevelopersIO](https://dev.classmethod.jp/articles/20261222-cc-updates-v2-1-354/)와 [turboai](https://www.turboai.dev/blog/claude-opus-5-6-claude-code) 정리. Anthropic 릴리스 노트와 다르면 릴리스 노트를 따른다.
