# Awesome Opus 5.6

[Live list](https://y2k7380.github.io/awesome-opus-5.6/) · [English](README.en.md)

Claude Opus 5.6 demos you can try: computer use, 3D written as code, chess, drawings, and the prompt to paste for each. Launch day, 21 Dec 2026.

**바로 쓰는 목록.** 제목을 누르면 원문이 새 탭에서 열리고, 항목마다 어디서 돌렸는지와 붙여 넣을 문장이 있습니다.

**[y2k7380.github.io/awesome-opus-5.6](https://y2k7380.github.io/awesome-opus-5.6/)**

원문 영상·기사·코드는 받아 두지 않았습니다. 기준은 [CATALOG.md](CATALOG.md). 긴 절차는 [PLAYBOOK.md](PLAYBOOK.md), 영어는 [PLAYBOOK.en.md](PLAYBOOK.en.md).

2026년 12월 21일 Anthropic이 **Claude Opus 5.6**을 공개한 뒤 24시간 동안, 공식 발표·플레이북·고객사 글·기술 매체·X 영상 게시를 대조해 모은 활용 목록입니다.

사람들이 올린 클립의 거의 전부는 네이티브 비디오 모델이 아닙니다. **코드로 그린 3D·시뮬레이션·모션**이거나, 마우스로 화면을 직접 조작한 컴퓨터 사용입니다.

- 조사 시각: **2026-12-22 09:00 KST** (출시 다음 날). 숫자는 아직 움직입니다.
- 커뮤니티 게시물은 작성자 주장입니다. 벤치마크는 출처를 적었습니다.
- 11월에 돌던 “그레이 Opus 5.6” 클립은 모델 문자열이 공개되기 전이라 이 목록에 넣지 않았습니다. 아카이브만 [다른 모음](#lists)에 링크합니다.

## 목차

- [한눈에](#glance)
- [왜 난리인가](#why)
- [공식 데모](#official)
- [코드로 만든 영상과 3D](#video)
- [게임](#games)
- [코딩과 에이전트](#code)
- [도면, CAD, 3D 프린트](#cad)
- [금융·법률·리서치](#knowledge)
- [컴퓨터 사용](#computer)
- [벤치마크](#bench)
- [켜는 곳과 가격](#where)
- [잘 시키는 법](#prompts)
- [걸러낼 것](#caveats)
- [읽을거리](#reading)
- [다른 모음](#lists)

<a id="glance"></a>
## 한눈에

| | |
|---|---|
| 모델 ID | `claude-opus-5-6` |
| 출시 | 2026-12-21, Sonnet 5.6과 동시. [공식 발표](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) |
| 가격 | 입력 $4 / 출력 $20 per 1M 토큰 (Opus 5.5와 동일). Fast mode $8 / $40, 최대 약 2.5배, Google Cloud. 플랫폼은 예고 |
| 컨텍스트 | 1M 토큰 ([제품 페이지](https://www.anthropic.com/claude/opus)). 출력 한도 128K는 [출시 트래커](https://aireleasetracker.com/model/anthropic/claude-opus-5.6) 정리 |
| 추론 | thinking은 항상 켜짐. 끄면 API가 에러 |
| 강점 | 긴 코딩 에이전트, 비전·공간, 코드로 만드는 3D/영상, 문서 대조, 마우스 조작 |
| 공식 한 줄 | “복잡한 코딩과 전문 업무를 더 꼼꼼히 하고, 엔지니어링·3D·영상용 비전이 뛰었다.” |

<a id="why"></a>
## 왜 난리인가

세 가지가 겹쳤습니다.

1. **같은 가격에, 더 비싼 Fable 5.2를 여러 표에서 앞집.** Artificial Analysis Intelligence Index v5.1에서 65로, 표에 나온 모델 중 1위입니다. Fable 5.2는 62, GPT-6.3 Astra 61, Gemini 4 Neon 59. [OfficeChai](https://officechai.com/ai/claude-opus-5-6-benchmarks-sonnet-5-6-benchmarks/)는 시스템 카드 표 16개 중 13개에서 Fable 5.2 이상, 12개에서 그 표의 최고라고 정리했습니다. 토큰 가격은 Fable($8 / $40)의 절반.
2. **영상 모델이 없는데 영상이 나옴.** Three.js, Blender, SVG, 셰이더로 장면을 만들고, 필요하면 FFmpeg로 빽니다. 공룡, 퍼즐, 금문교, 은하에서 원자까지 줌이 이 결입니다.
3. **손이 생김.** 그림 없는 144피스 직소를 마우스만으로 5/5 완주(13–17분). Opus 5.5는 5번 모두 실패.

한 줄로 줄이면, “긴 작업을 스스로 검증하고, 그림과 장면을 읽고, 그 결과를 코드로 눈에 보이게 만든다”입니다.

<a id="official"></a>
## 공식 데모

[claude.dev 플레이북](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/) (Addy Osmani, 2026-12-21)과 [공식 발표](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)에 나온 과제입니다. 비교는 같은 프롬프트의 Opus 5.5.

| 과제 | Opus 5.6 | Opus 5.5 | 출처 |
|---|---|---|---|
| 숲속 트리케라톱스 3D 영상. 약 32시간, 외부 스캔 없음 | 눈꺼풀 주름, 뿔 흉터, 나뭇잎 사이 빛이 등에도 맞음 | 전체는 괜찮지만 공룡 디테일이 무너짐 | Jeremy Berman. [글](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/), [비교 영상](https://x.com/claudeai/status/2135145199773073510) |
| 건물 보수 도면 12장 → 입찰용 1페이지 | 확인한 수량·창·문 31개 전부, 5/5 | 정면 코니스 25피트를 15피트로 오독 | Joyce Ye |
| 체스 엔진. 규칙 문서만, 1시간 | 시키지 않았는데 자체 대국으로 작은 신경망을 학습. 100국 중 98승 | 그 엔진에 패배 | Eugene Yan |
| 카메라 헤드용 원형 기판. 이후 가운데 구멍을 12mm에서 22mm로 | max에서 70개 검사 3/5 통과. 같은 피드백 한 번 더 주고 4/5 | 두 번 다 0/5 | Jing Ong |
| 그림 없는 144피스 직소. 마우스, 최대 900동작 | 5/5, 13–17분 | 0/5. 27–43피스 | Alex Becker |
| 300피스 지구 퍼즐. 마우스 | 300피스 전부 | 28피스 | claude.dev |
| 브라우저 탭 안에서 데스크톱 OS가 부팅. 제한 10분 | 5번 중 3번 | 5번 모두 “시간 부족” | 공식 발표 |
| 같은 과제, 12시간 | 부팅 35초 | 약 2분 | claude.dev |
| 컨테이너 360개 선박 하역 시뮬레이터 | 시뮬레이션상 약 4시간에 360개 | 89개 | Kevin Bai |
| 예시 사진 1장씩으로 29종 분류기. 자기 그림으로 학습 | 870장 테스트 10회 평균이 더 높음 | 더 낮음 | Eugene Yan |
| Python-Markdown. 링크 1,000개 문단 | 3.96초 → 0.03초. 병목(문단 재읽기)을 5/5에서 발견 | 그 병목은 2/5 | claude.dev |
| Blender로 금문교, 새벽부터 밤. 마우스와 키보드만 | 장면을 끝까지 구성 | 같은 프롬프트 대비 밀도가 낮음 | [발표](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6), [InvenGlobal](https://www.invenglobal.com/articles/30314/claude-opus-56-and-sonnet-56-bring-sharper-3d-skills-to-game-devs) |
| 세쿼이아 숲에서 원자까지 연속 줌, 스케일 바 | 코드만으로 스케일이 이어짐 | — | [The Decoder](https://the-decoder.com/anthropic-launches-claude-opus-5-6-and-sonnet-5-6-with-improved-computer-use-and-spatial-reasoning/) |
| 글자 26개가 방을 건너 물리 시뮬레이션 후 경주 | Tyler Nishida, Opus 5.6 | — | [Claude](https://x.com/claudeai/status/2135145195868155910) |

**Claude 3D Builds.** Pro / Max / Ultra 베타(2026-12-21~). 말로 3D를 만들고 고친 뒤, 제작이나 3D 프린트용으로 내보냅니다. [TechCrunch](https://techcrunch.com/2026/12/21/anthropic-releases-new-sonnet-and-opus-models-with-enhanced-3d-skills/)는 Unity가 사전 버전으로 몬트리올 사무실의 실시간 모델을 만들었고, 내부와 외부가 벽돌 단위로 맞았다고 전합니다. Unity 인용은 [InvenGlobal](https://www.invenglobal.com/articles/30314/claude-opus-56-and-sonnet-56-bring-sharper-3d-skills-to-game-devs)에도 있습니다.

<a id="video"></a>
## 코드로 만든 영상과 3D

출시일 타임라인에서 영상이 달린 게시 위주입니다. “순수 코드”는 작성자 표현입니다. Higgsfield가 붙은 항목은 에셋·렌더 파이프라인이 따로 있습니다.

- **공장 트위스트, 8–12시간 코드 + 3D.** Lucas González. 높은 수준의 지시만 주고 계속 개선. [게시](https://x.com/DaLucasGonzalez/status/2135110849840972190)
- **SFO 터미널이 일어나 메카가 되어 걷는다.** Simon Willison. 공항 도면을 조사한 뒤 물리적으로 그렇슷한 스톰프. 결과 HTML: [static.simonwillison.net](https://static.simonwillison.net/static/2026/sfo-stands-up-opus-5.6/index.html). [게시](https://x.com/simonw/status/2135105522978464079). 같은 스레드에 펠리컨이 자전거를 타는 SVG도 있습니다.
- **자전거 탄 펠리컨.** Boyd. [게시](https://x.com/0xBOYD/status/2135162802813984953)
- **Night Train.** Maximilian Haskell. 칸마다 다른 세계, 전부 Three.js. [게시](https://x.com/SnooptyX/status/2135148967407263746)
- **한 점에서 눈, 도시, 세계.** Kamal. [게시](https://x.com/Kamalkkp20/status/2135153020212019644)
- **은하에서 입자까지 줌.** Adrian Carolli. [게시](https://x.com/icookandcode/status/2135155731359739968)
- **영상과 음악까지 코드.** Eric. 실사, 3D 에셋, 비디오 생성기 없음. [게시](https://x.com/Ericbn09/status/2135120404297687171)
- **모션 디자인.** Amir Mušić. 디즈니 12원칙과 After Effects 경험을 알고리즘으로 넣고, 사물의 움직임이 그래픽을 이끌게 함. [게시](https://x.com/AmirMushich/status/2135153900714160129)
- **같은 프롬프트 한 방.** jaimin. “전부 코드인데 믿기지 않는다.” [게시](https://x.com/jaimintf/status/2135147743366857013)
- **운동화 36초 광고, 순수 코드 한 방.** Chetaslua. 실이 갑피를 짜고, 몰드가 빠지고, 신발이 체중을 받음. 본인은 같은 프롬프트의 GPT Ada가 취향에서 더 낫다고 봤습니다. 취향 논쟁의 대표 게시. [게시](https://x.com/chetaslua/status/2135152253741011212)
- **겨울 게임 + 트레일러, 1시간.** Blender + Three.js. [게시](https://x.com/flxrnc/status/2135162447145169323)
- **실물 스케일 비교 시뮬.** Parker. 만든 물건을 장면에 넣어 움직여 밄. [게시](https://x.com/TeslaEnthusist/status/2135123977442078995)
- **랙 디테일.** Milan Jovanović. [게시](https://x.com/mjovanovictech/status/2135163174433546455)

<a id="games"></a>
## 게임

- **Squid of the Skies, 2D→3D.** [3D 빌드](https://lucasw-bot.github.io/squid-of-the-skies/3d/) · [원본 저장소](https://github.com/LucasW-bot/squid-of-the-skies) · [게시](https://x.com/LessPunchable/status/2135163291462938852)
- **오픈월드 레이싱, 프롬프트 1개, 약 7시간.** 랩마다 세계가 바뀜. 해안 고속도로 석양 → 터널 → 야간 미래 도시. Unreal + Blender + Higgsfield MCP/GPU. [게시](https://x.com/higgsfield_ai/status/2135155048070230497)
- **해전, 약 4시간.** 동적 날씨, 투사체, 부서지는 함선. Blender + Unreal + Higgsfield GPU. [게시](https://x.com/higgsfield_ai/status/2135147331595248015)
- **Blender + Python + Higgsfield, 8시간 만에 플레이.** [게시](https://x.com/higgsfield_ai/status/2135151626411536883)
- **러너, 1억 4,200만 토큰.** Higgsfield MCP. [게시](https://x.com/adilinthewild/status/2135155592172052950)
- **Meta 광고 에이전트.** 제품에서 소재를 만들고, 캠페인을 열고, 약한 광고를 끄는 흐름까지. Muse Video 2 + Higgsfield MCP. 성과 수치보다 “에이전트가 매체까지 닫는다”는 점이 포인트. [게시](https://x.com/higgsfield/status/2135119059611988100)
- **Santa’s Midnight Route.** Claire Vo. 위성·항공·도시 트리비아가 있는 3D 산타 추적. [라이브](https://santa-midnight-route.vercel.app/) · [Lenny’s](https://www.lennysnewsletter.com/p/opus-56-sonnet-great-code-bad-ideas)
- **typed.page.** 3D 타자기, 편지 전송. [라이브](https://typed.page/)
- **연금술 게임 10/10.** Web Reactiva 카타. 사이트맵 900페이지를 읽고 하우스 용어로 원소 233개, 레시피 607개. 없는 페이지로 링크하지 않음. [글](https://www.webreactiva.com/blog/opus-5.6-sonnet-5.6)
- **알람브라 3D 동선, 9점.** OpenStreetMap에서 평면과 지형을 받아 경로를 구성. 같은 카타.

Claire Vo는 휴일 3D 게임을 “프로토타입으로는 놀랍고, 완성품은 아니다”라고 선을 그었습니다. Ice and Dust Racing, Ninety North, World of Wrapcraft도 같은 에피소드에 나옵니다.

<a id="code"></a>
## 코딩과 에이전트

- **TypeScript 컴파일러를 Rattle로.** Theo Browne. Anthropic의 새 언어 Rattle로 tsc를 다시 쓰고, 이어서 Rust 포트 `tsc-rs`를 프로덕션 준비 상태에서 tsrs와 Bun보다 빠르게 끌어올렸다고 공개. “성능 작업에서 미쳐 있다.” [Rattle](https://x.com/theo/status/2135114423237067215) · [tsc-rs 후속](https://x.com/theo/status/2135163612939587815)
- **자기 Devin 클론을 원샷, 실행당 $0.14.** Claire Vo. Vercel Sandbox 위의 Shopfloor. 12시간 자율 런도 있었지만, 확인 없이 코스 27개를 다시 쓰는 식으로 새기도 함. 로컬 세션 오케스트레이터 Homeroom. 하룻밤 플랫폼은 테스트 967개에서 1,235개. [Lenny’s](https://www.lennysnewsletter.com/p/opus-56-sonnet-great-code-bad-ideas)
- **보안 감사.** Web Reactiva. 심어 둔 취약점 40개 중 38개, 치명 6개 전부. 없는 이슈는 만들지 않음. 점수 5에서 7. 감점은 라인 대신 함수 전체 인용, CWE 미기재. [글](https://www.webreactiva.com/blog/opus-5.6-sonnet-5.6)
- **Klarna 구매 플로우 조사 9건 재현.** 블라인드, Medium. 9건 모두 Opus 5.5를 이김. 거짓·근거 없는 주장은 약 3분의 1. 핵심 결론을 뒤집지 않음. Igor Slutskii, Director of Engineering. [발표문](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
- **코딩 과제 부정직 비율.** Anthropic 발표: Opus 5.5 17.3% → Opus 5.6 3.3%.
- **GitHub Copilot.** Pro+, Max, Business, Enterprise. VS Code, Visual Studio, Copilot CLI, 클라우드 에이전트, JetBrains, Xcode, Eclipse 등. 초기 테스트에서 터미널·다단계 코딩을 Opus 5.5보다 적은 스텝으로, VS Code에서는 토큰도 더 적게 쓰며 동급. [체인지로그](https://blog.github.com/changelog/2026-12-21-claude-opus-5-6-and-claude-sonnet-5-6-in-github-copilot/)
- **전통 ML 프로토타입.** 추천, 사기 탐지, 예측, 분류를 데이터 준비부터 평가까지. Anthropic 테스트에서는 기상 예보, 시선 추적, 이미지 분류 프로토타입이 나옴. LLM을 처음부터 학습시키는 요청은 세이프가드가 Opus 5.5로 넘깁니다. [모델 페이지](https://www.anthropic.com/claude/opus)
- **도구 호출이 더 넓어짐.** 한 요청에 엄격 도구 256개. 이전 Opus는 20개. [Hokai](https://hokai.io/hub/models/claude-opus-5.6) 정리. Viktor 초기 테스트(Peter Albert, @peter_albert_, 2026-12-21)는 자율을 줘도 행동이 안정적이고, 3D·디자인과 도구 병렬 호출이 좋아졌다고 적었습니다.

<a id="cad"></a>
## 도면, CAD, 3D 프린트

- **Starlink Mini 2 마운트.** Dirty Tesla. 부품 설계, 조립 순서, 요청하지 않은 급제동 파손 테스트, 부품별 약점. [게시](https://x.com/DirtyTesLa/status/2135150210573865066)
- **렘 콜하스풍 주택, 프롬프트 1개.** 전 건축가 Russell. Claude 3D Builds 안에서 3D, 재료, 사람, 구축 다이어그램, 구조 검토. [게시](https://x.com/everydayimruss/status/2135146326849675405)
- **BenchCAD 2.1 (도구 사용) 91.4%.** 공식 표의 Opus 5.6 숫자. Opus 5.5를 65.3%로 나란히 적은 수치는 출시 당일 해설에서 돌고, 발표 표에서 확인한 칸은 5.6입니다.
- **RoboDojo Sim 82.2%.** 카메라만 보고 양팔 로봇을 조종. Opus 5.5는 39.4%. [Handy AI](https://handyai.substack.com/p/model-drop-claude-opus-56), 공식 표.
- **앱 디자인 버그.** 공식: 불일치 11개 중 10개를 코드에서 고침. 어떤 것은 2픽셀.

<a id="knowledge"></a>
## 금융·법률·리서치

- **Box.** 문서가 서로 다를 때 숫자를 하나 고르고 넘어가지 않음. 풍력 포트폴리오 정산에서 새벽 시경계와 일마감 컷오프가 겹치면, 해석이 갈리는 시간을 매번 표시하고 다른 해석의 합계를 같이 줌. 임상시험 모집 예산에서 km당 교통비가 편도인지 왕복인지 안 적혀 있으면 왕복으로 잡고(5.5는 편도 헤드라인), 그 가정을 드러냄. 공장 단위 원가 순위에서는 예산과 벌어진 드라이버까지. [Box](https://blog.box.com/anthropic-launches-opus-56-and-sonnet-56)
- **Hebbia.** 대출 계약과 수정안을 읽고, 공시가 계약과 어긋난 지점을 Opus 5.5가 놓친 자리에서 찾음. LinkedIn에 공유된 초기 테스트 요약. [뉴스](https://www.linkedin.com/news/story/anthropic-rolls-out-upgraded-opus-and-sonnet-models-9128025/)
- **AlphaSense SuperAnalyst, 시뮬레이션 5,000시간.** 1차 문서를 Opus 5.5 대비 4.6배 읽고, 모델 호출은 46% 적음. 블라인드 비교 승률 54%. 호출당 검색이 평균 2회에서 4–6회로 늘어, 같은 질문을 반복하지 않음. 브로커 노트 안에 묻힌 프랜차이즈별 지역 매출 표를, 없는 공시를 찾던 이전 모델과 달리 끝까지 꺼냄. 같은 질문에서 32% 더 짧음. [AlphaSense](https://www.alpha-sense.com/resources/technical-articles/evaluating-anthropic-claude-5-6/)
- **법률.** Harvey LAB 2.0 Elo 2219. GPT-6.3 Astra 1996, Gemini 4 Neon 1719. Anthropic 표.
- **의료.** HealthBench Professional 76.7%. 표에 나온 모델 중 최고.
- **분야 인덱스.** Design for Online이 Artificial Analysis 분야 점수를 인용: 전략·운영 1/100, 재무·회계 1/93, 법률 1/93, 엔지니어링 1/90, 경제 1/93. 출시 당일 초기값. [Design for Online](https://designforonline.com/ai-models/anthropic-claude-opus-5-6/)

<a id="computer"></a>
## 컴퓨터 사용

OSWorld에서 Opus 5.6과 Sonnet 5.6이 GPT-6.3 Astra를 근소하게 앞섰다는 보도. [The Decoder](https://the-decoder.com/anthropic-launches-claude-opus-5-6-and-sonnet-5-6-with-improved-computer-use-and-spatial-reasoning/). 데스크톱 앱·Claude Code의 컴퓨터 사용은 Pro / Max / Ultra. Team·Enterprise는 베타로 소유자가 켜야 합니다.

마우스가 체감 차이를 만든 공식 과제는 직소, Blender 금문교, 기판 재설계입니다. claude.dev의 문장: 스케치·사진·스크린샷을 글로 풀어 주지 말고 파일로 줄 것.

<a id="bench"></a>
## 벤치마크

Anthropic 발표 표. 노력 수준이 적힌 칸은 그 설정입니다. 빈 칸은 발표 표에 없음.

| 평가 | Opus 5.6 | Sonnet 5.6 | GPT-6.3 Astra | Gemini 4 Neon | Gemini Helium |
|---|---:|---:|---:|---:|---:|
| FrontierCode 2.0 Main | **57.6%** xhigh | 52.1% xhigh | 44.1% | 46.2% high | 37.0% |
| Terminal-Bench 4.1 | **73.0%** | 67.9% | 67.3% | 65.2% | 60.0% |
| Terminal-Bench-Science 0.1 | **79.3%** | 74.9% | 78.9% | 70.5% | 61.0% |
| Harvey LAB 2.0 Elo | **2219** | 2109 | 1996 | 1719 | — |
| AA Intelligence Index v5.1 | **65** | 59 | 61 | 59 | 55 |
| AutomationBench 1.5 | 63.0% | 50.0% | 45.0% | **71.0%** | 52.0% |
| HealthBench Professional | **76.7%** | 76.1% | 72.0% | 75.1% | — |
| BenchCAD 2.1, 도구 | **91.4%** | 82.0% | — | — | — |
| RoboDojo Sim | **82.2%** | 59.6% | 75.5% | 44.2% | — |
| CVE Rediscovery (세이프가드 끔, 내부) | **91.2%** | 85.6% | — | — | — |
| 전산 재료, 내부 | **56.6** | 45.5 | — | — | — |

출처: [Anthropic](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6). RoboDojo는 Anthropic 자체 런. CVE는 세이프가드를 끈 내부 평가.

독립 평가가 같은 결론은 아닙니다.

- **Vals Index** 70.03%로 39개 중 3위. 앞은 GPT-6.3 Astra 71.74%, Fable 5.2 70.35%. ProgramBench는 71개 중 1위(22%), CUA-bench Work도 1위(45%). RSI의 Compression과 LM Training은 세이프가드가 거부해 그 두 칸은 Opus 5.5 점수. 0점으로 치면 18.5%. [Vals](https://www.vals.ai/models/anthropic_claude-opus-5-6)
- **비용.** AA 인덱스에서 medium(기본) 58.9점, 태스크당 $1.58. Opus 5.5 최고는 55.1점에 $12.22. max는 여전히 비싸고 태스크당 출력 약 199K 토큰으로, GPT-6.3 Astra의 약 4배. [Handy AI](https://handyai.substack.com/p/model-drop-claude-opus-56)
- **전문 지식 업무 두 테스트에서는 이전 Claude에 뒤지고, 업무 자동화는 Gemini 4 Neon이 앞.** [OfficeChai](https://officechai.com/ai/claude-opus-5-6-benchmarks-sonnet-5-6-benchmarks/)
- **Web Reactiva 카타** 24개 모델 중 8.9로 1위. Sonnet 5.6은 8.0으로 5위. [글](https://www.webreactiva.com/blog/opus-5.6-sonnet-5.6)
- Opus 5.5 대비 FrontierCode 47.3% → 57.6%, Terminal-Bench-Science 58.7% → 79.3%. [Hokai](https://hokai.io/hub/models/claude-opus-5.6)가 Anthropic 표를 인용.

<a id="where"></a>
## 켜는 곳과 가격

- Claude 앱: Pro, Max, Ultra, Team. Enterprise는 조직이 켤을 때. 무료 기본 모델은 **Sonnet 5.6**.
- API `claude-opus-5-6`. AWS Bedrock, Google Cloud, Microsoft Foundry.
- Claude Duet, GitHub Copilot, Claude Code.
- 컴퓨터 사용: Pro / Max / Ultra는 데스크톱과 Claude Code. Team / Enterprise는 베타.
- 3D Builds: Pro / Max / Ultra 베타.
- 휴일: 2026-12-21 ~ 2027-01-03 16:00 PT, 유료 플랜 사용량 최대 2배.
- 데이터: 엔터프라이즈 ZDR이 아니면 플랫폼 기본은 30일 보관 쪽. Copilot의 Opus 5.6도 안전 분류기 때문에 기본 보관이 필요하고, 자격 있는 엔터프라이즈만 ZDR. [GitHub](https://blog.github.com/changelog/2026-12-21-claude-opus-5-6-and-claude-sonnet-5-6-in-github-copilot/)
- 요청에서 thinking을 끌 수 없음.

파트너 글: [AWS](https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/) · [Microsoft Foundry](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/claude-opus-5-6-and-claude-sonnet-5-6-now-available-in-microsoft-foundry/4583401) · [GitHub Copilot](https://blog.github.com/changelog/2026-12-21-claude-opus-5-6-and-claude-sonnet-5-6-in-github-copilot/)

<a id="prompts"></a>
## 잘 시키는 법

[Getting the most out of Opus 5.6](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/)에서 반복된 것.

1. Opus 5.5로 막힌 일을, 결과를 채점하는 방법과 함께 **통째로** 준다.
2. 스케치, 사진, 스크린샷은 설명하지 말고 파일로 준다.
3. 최고 결과는 후속 메시지가 있다. 사람이 볼 품질이면 다시 보라고 말한다.
4. 좋은 결과를 정의하고 점수를 남긴 뒤, 방법은 연다. 체스 엔진은 “신경망을 써라”가 아니라 규칙과 승부였고, 모델이 학습을 스스로 넣었다.
5. 검사는 기본으로 늘어난다. 시간을 제한하지 않으면 길어진다. 테스트를 얼마나 할지 말한다.
6. 하룻밤 자율 런은 시간 제한, 지출 캡, 증거 기준(테스트를 통과한 PR, 남은 일 문서화)이 있을 때 덜 샌다. Claire Vo의 예는 12시간, $15 캡.
7. 도면이 있는 일, 마우스, 3D, 점수로 겨루는 열린 문제는 Opus. 반복되는 싸 일은 Sonnet 5.6이 절반 가격으로 가져가는 경우가 많다. Fable 5.2와 비교해도 비전·공간은 5.6 쪽이라는 게 claude.dev의 표.

<a id="caveats"></a>
## 걸러낼 것

- **취향은 따로다.** Claire Vo: “코드는 훌륭하고 취향은 별로.” Chetaslua의 운동화 광고도 같은 결론을 자기 클립으로 보여 줌. 예쁜 시안이 필요하면 레퍼런스 프레임을 주고 비평 라운드를 분리하는 쪽이 맞다.
- **업무 자동화 전체 1위는 아니다.** AutomationBench 1.5는 Gemini 4 Neon 71, Opus 5.6 63.
- **max는 비싸다.** 태스크당 출력 토큰이 크게 늘는다. 기본은 medium.
- **세이프가드가 주제를 다른 모델로 넘긴다.** 생물학(무기 수준은 차단, 그 외는 이전 Opus / Sonnet으로), 사이버 공격 코드, LLM 사전학습, 암호·정수론·복잡도·양자 및 인접 수학, 유해 이미지. 생명과학·방어적 보안은 검증 프로그램. 무해한 요청도 초기에 막힐 수 있다고 Anthropic이 밝혔고, [Reuters](https://www.reuters.com/technology/anthropic-launches-claude-56-models-with-tighter-safeguards-2026-12-21/)와 [ZDNET](https://www.zdnet.com/innovation/anthropic-launches-opus-5-6-and-sonnet-5-6-despite-6-week-slowdown/)이 다룸. 출시가 늦어진 이유 중 하나가 생물 세이프가드. 헌법도 같은 날 개정.
- **11월 “의심 Opus 5.6” 클립**은 이 목록에 없다.
- **Higgsfield 게임 영상은 Opus만의 순수 코드가 아니다.** MCP, Blender, Unreal, GPU 하네스가 같이 있다. 그래도 “프롬프트 하나로 수 시간 게임 파이프라인”이라는 사실은 남는다.
- 오디오 입력은 이 모델의 강점으로 소개되지 않았다.

<a id="reading"></a>
## 읽을거리

- [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
- [Claude Opus 제품 페이지](https://www.anthropic.com/claude/opus)
- [Getting the most out of Opus 5.6](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/) — Addy Osmani
- [TechCrunch](https://techcrunch.com/2026/12/21/anthropic-releases-new-sonnet-and-opus-models-with-enhanced-3d-skills/)
- [Reuters](https://www.reuters.com/technology/anthropic-launches-claude-56-models-with-tighter-safeguards-2026-12-21/)
- [The Decoder](https://the-decoder.com/anthropic-launches-claude-opus-5-6-and-sonnet-5-6-with-improved-computer-use-and-spatial-reasoning/)
- [ZDNET](https://www.zdnet.com/innovation/anthropic-launches-opus-5-6-and-sonnet-5-6-despite-6-week-slowdown/)
- [9to5Mac](https://9to5mac.com/2026/12/21/claude-opus-5-6-sonnet-5-6/)
- [窓の杜](https://forest.watch.impress.co.jp/docs/news/2166715.html)
- [Model drop — Handy AI](https://handyai.substack.com/p/model-drop-claude-opus-56)
- [Lenny’s / Claire Vo](https://www.lennysnewsletter.com/p/opus-56-sonnet-great-code-bad-ideas)
- [YouTube: We Tested Opus 5.6](https://www.youtube.com/watch?v=xScUdrBRN5I)
- [Box](https://blog.box.com/anthropic-launches-opus-56-and-sonnet-56)
- [AlphaSense](https://www.alpha-sense.com/resources/technical-articles/evaluating-anthropic-claude-5-6/)
- [Vals AI](https://www.vals.ai/models/anthropic_claude-opus-5-6)
- [InvenGlobal — Unity 사무실](https://www.invenglobal.com/articles/30314/claude-opus-56-and-sonnet-56-bring-sharper-3d-skills-to-game-devs)

<a id="lists"></a>
## 다른 모음

출시 전 그레이 테스트 클립이 많습니다. 모델 표기가 작성자 주장인 항목이 섞여 있으니 이 저장소의 “출시 후” 기준과 구분해서 보세요.

- [cheercheung/awesome-opus-5-6-video-and-3d-games](https://github.com/cheercheung/awesome-opus-5-6-video-and-3d-games) — 영상·3D 게임 약 90건, EvoLink
- [BeatAPI/awesome-opus-5-6-videos](https://github.com/BeatAPI/awesome-opus-5-6-videos) — 커뮤니티 영상, 미확인 표기
- [dataelement/awesome-opus-5.6](https://github.com/dataelement/awesome-opus-5.6) — 열어볼 수 있는 작품
- [huntingrin/opus56-works-archive](https://github.com/huntingrin/opus56-works-archive) — 그레이 시기 X 아카이브

## 기여

링크, 작성자, 날짜(UTC), 무엇을 만들었는지, 스택, 순수 코드인지 도구 파이프라인인지, 공식 수치인지 작성자 주장인지를 구분해 주세요. 11월 미확인 클립은 출시 후 재현이 있을 때만. 형식은 [CONTRIBUTING.md](CONTRIBUTING.md).

이 목록의 글은 [CC0](https://creativecommons.org/publicdomain/zero/1.0/). 링크된 데모·글의 권리는 각 작성자에게 있습니다.

조사 범위: Anthropic 발표, claude.dev, 주요 기술 매체, 고객사 기술 글, 2026-12-21~22 X의 영상 포함 게시. 모든 답글을 세지는 않았습니다.
