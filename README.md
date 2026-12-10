# Hyperframe Reference Studio

**참고 영상을 보고, 그 배치와 움직임을 내 글로 다시 만들어, 내 컴퓨터에서 MP4로 뽑아 주는** AI 코딩 도구용 스킬이에요.

AI가 참고 영상에서 프레임을 뽑아 읽고 → 화면을 HTML로, 움직임을 시간표로 짜고 → [HyperFrames](https://github.com/heygen-com/hyperframes)로 영상을 뽑은 뒤 → **뽑힌 MP4에서 다시 프레임을 꺼내 눈으로 확인**하고 나서야 "다 됐어요"라고 말해요.

[English](README.en.md) · [6초 예제 영상](docs/media/studio-demo.mp4) · [검증 기록(영문)](docs/VERIFICATION.md)

<img src="docs/media/studio-demo.gif" width="360" alt="6초 예제: 구도 패널, 움직이는 경로, 필름 띠가 차례로 들어오는 세로 영상">

## 이 방식으로 만든 영상

**경력 사례 10개 → 100초 세로 영상**(1080×1920 · 30fps · 10장면 × 10초 · 무음). 장면마다 카드가 차례로 올라오고, 숫자가 0부터 오르고, 도표가 이어져요. 아래는 그 영상의 몇 구간을 잘라 만든 GIF예요.

<table>
<tr>
<td align="center"><img src="docs/media/resume-01-enter.gif" width="190" alt="첫 장면: 제목 아래로 카드 세 장이 차례로 올라오고 아래 성과 칸이 채워짐"><br><sub>01 · 카드가 차례로 올라와요</sub></td>
<td align="center"><img src="docs/media/resume-05-numbers.gif" width="190" alt="장면 전환 뒤 숫자가 -0%에서 -90%, -70%로 오르고 막대가 줄어듦"><br><sub>04 → 05 · 숫자가 −90%까지</sub></td>
<td align="center"><img src="docs/media/resume-07-diagram.gif" width="190" alt="도구 네 개 아래로 선이 이어지며 허브 하나로 모이는 도표"><br><sub>06 → 07 · 도구 넷이 허브 하나로</sub></td>
<td align="center"><img src="docs/media/resume-08-runners.gif" width="190" alt="대기 작업이 러너 둘로 흘러가며 진행 막대가 차오름"><br><sub>08 · 작업이 러너로 흘러가요</sub></td>
</tr>
</table>

<img src="docs/media/resume-overview.jpg" alt="100초 영상의 장면 10개를 MP4에서 꺼내 한 장에 모은 그림">

<sub>장면 10개를 **렌더한 MP4에서 직접 꺼내** 한 장에 모은 그림이에요. 검사 다섯 단계의 ⑤번이 이렇게 남아요. 만든 과정은 [실제로 이렇게 만들었어요](#실제로-이렇게-만들었어요)에 있어요.</sub>

## 먼저 말 몇 개

| 말 | 뜻 |
|---|---|
| HyperFrames | HeyGen이 공개한 무료 렌더 엔진. HTML 화면을 한 프레임씩 찍어 MP4로 만들어요 |
| 스킬 | AI 코딩 도구(Claude Code · Codex)가 읽는 작업 설명서(`SKILL.md`). 이 레포가 그거예요 |
| 컴포지션 | 영상 한 편 = HTML 화면 한 장 + 시간표 하나 |
| GSAP | "몇 초에 무엇이 어디서 어떻게 움직인다"를 시간표로 짜는 자바스크립트 도구 |
| SRT | 자막 파일. 번호, `시작 --> 끝`, 문장이 블록으로 이어져요 |
| lint · check · render | 문법 검사 · 정한 순간들을 브라우저로 찍어 배치 검사 · 영상으로 뽑기 |

## 무엇을 해 주나

- 참고 영상에서 **프레임을 뽑아** 배치 · 글자 · 재질 · 움직임 순서를 표로 적어요(장면 명세).
- 그 표대로 **HTML 화면 + GSAP 시간표**를 짜요. 진행자 · 앱 테두리처럼 만들 대상이 아닌 것은 걸러요.
- SRT를 주면 **자막 블록 하나 = 장면 하나**. 글자 · 띄어쓰기 · 줄바꿈 · 시간을 한 글자 한 밀리초도 바꾸지 않아요.
- 내 컴퓨터에서 MP4로 뽑고, **길이를 재고, 프레임을 꺼내 직접 봐요**.
- 검사가 하나라도 실패하면 "완료"라고 하지 않고, 실패한 명령과 다음 할 일을 알려 줘요.

하지 않는 것: 픽셀까지 똑같이 베끼는 자동 모델이 아니고, 웹 서비스도 아니에요. 참고 영상과 달라진 점은 숨기지 않고 보고해요.

## 설치

**Claude Code**

```sh
npx skills add dearyour/hyperframe-reference-studio --skill hyperframe-reference-studio --agent claude-code --global --copy --yes
```

**Codex**

```sh
npx skills add dearyour/hyperframe-reference-studio --skill hyperframe-reference-studio --agent codex --global --copy --yes
```

설치한 뒤 도구를 다시 켜거나 새 세션을 열어요. `--global`을 빼면 지금 폴더(프로젝트)에만 설치돼요.
설치는 공개 도구 [Skills CLI](https://github.com/vercel-labs/skills)가 해요. 스킬 설치만으로 아래 준비물까지 깔리지는 않아요.

| 도구 | 부르는 법 |
|---|---|
| Claude Code | `/hyperframe-reference-studio 하고 싶은 말` |
| Codex | `$hyperframe-reference-studio 하고 싶은 말` |

## 준비물

| 필요한 것 | 확인 명령 | 없으면(macOS) |
|---|---|---|
| Node.js 22 이상 | `node --version` | `brew install node` |
| Python 3.10 이상 | `python3 --version` | `brew install python` |
| FFmpeg · ffprobe | `ffmpeg -version` · `ffprobe -version` | `brew install ffmpeg` |
| 인터넷 · 디스크 여유 | — | 첫 설치 때 npm 패키지와 렌더용 Chromium을 내려받아요 |

**계정은 필요 없어요.** Manus 로그인 · 크레딧도, HeyGen 계정도 쓰지 않아요. 렌더는 전부 내 컴퓨터에서 해요.
AI 코딩 도구 자체의 요금 · 사용량 한도만 따로예요.

## 5분 만에 예제 한 편 뽑아 보기

스킬에 들어 있는 6초짜리 예제를 새 폴더로 복사해서 그대로 뽑아 봐요.

```sh
# 1. 예제를 새 폴더로 복사 (이미 있는 폴더에는 덮어쓰지 않아요)
python3 ~/.claude/skills/hyperframe-reference-studio/scripts/new_project.py ./my-video
#    Codex로 설치했다면: ~/.codex/skills/hyperframe-reference-studio/scripts/new_project.py
#    이 레포를 받아 왔다면: skills/hyperframe-reference-studio/scripts/new_project.py

cd my-video
npm ci            # 2. 고정된 버전으로 설치 (HyperFrames 0.8.121 · GSAP 3.15.0)
npm run setup     # 3. GSAP 파일과 라이선스를 프로젝트 안(assets/vendor)으로 복사
npm run lint      # 4. 문법 검사 — 0 errors 가 나와야 해요
npm run check     # 5. 0초 ~ 5.97초의 8순간을 브라우저로 찍어 배치 · 글자 대비 검사
npm run render    # 6. out.mp4 만들기 (첫 렌더는 Chromium을 내려받아 오래 걸릴 수 있어요)

# 7. 길이 재기 — 6.000000 이 나와야 해요
ffprobe -v error -show_entries format=duration -of csv=p=0 out.mp4
```

`out.mp4`가 1080×1920 · 30fps · 180프레임 · 6초로 나오면 성공이에요.
어느 단계든 에러가 나면 그 단계에서 멈추고 메시지부터 봐요. 다음 단계로 넘어가 "일단 됐다"고 치지 않아요.

## 어떻게 만드나 — 한 편이 나오기까지

### 1. 재료 챙기기

| 재료 | 예 | 없으면 |
|---|---|---|
| 참고 영상 또는 캡처 | `ref.mp4`, 화면 녹화, 프레임 캡처 몇 장 | 원하는 느낌을 말로 적어요 |
| 넣을 글 | 제목 · 문장 · 숫자 | — |
| 자막(SRT) | `captions.srt` | AI가 장면 시간을 직접 정하고, 정했다고 알려 줘요 |
| 크기 | 세로 9:16 1080×1920 · 가로 16:9 1920×1080 · 정방형 1080×1080 | AI가 물어봐요 |
| 참고할 구간 | "0~6초, 카드 세 장이 올라오는 부분" | AI가 영상 전체를 훑고, 대상이 애매하면 물어봐요 |

> 캡처 한 장으로는 **언제 · 얼마나 빠르게** 움직이는지 알 수 없어요. 움직임을 따라 하고 싶으면 영상(또는 연속 캡처)을 주세요.

### 2. 부탁하기 — 지시문 틀

아래 틀을 복사해 빈칸만 바꿔 쓰면 돼요. 칸을 나눠 적을수록 결과가 덜 흔들려요.

```text
/hyperframe-reference-studio 첨부한 ref.mp4의 0~6초(카드 세 장이 차례로 올라오는 부분)를 내 글로 다시 만들어 줘.

[영상 규격]
세로 9:16, 1080×1920, 30fps. 전체 길이는 자막 마지막 끝 시간과 정확히 같게.

[가져올 것 · 버릴 것]
가져올 것: 카드 배치, 제목과 본문의 크기 차이, 카드가 아래에서 올라오는 순서와 속도.
버릴 것: 영상 속 진행자, 앱 화면 테두리, 원래 로고.

[넣을 글]
첨부한 captions.srt. 블록 하나 = 장면 하나. 문장 · 띄어쓰기 · 줄바꿈 · 시작 · 끝 시간 그대로.
자막 사이 빈 구간도 그대로 두고, 한글 글꼴은 라이선스 있는 로컬 파일로.

[실행 · 검증]
내 컴퓨터에서 lint → check → render 하고, ffprobe로 길이를 재고, MP4에서 프레임을 꺼내 직접 봐 줘.
실패하면 완료라고 하지 말고 실패한 명령 · 원인 · 다음 할 일을 알려 줘.

[받을 것]
out.mp4, 고칠 수 있는 프로젝트 폴더, 쓴 명령과 HyperFrames 버전, 장면별 시간표, 참고 영상과 다른 점.
```

Codex에서는 맨 앞을 `$hyperframe-reference-studio`로 바꿔요.

### 3. AI가 참고 영상을 읽어요

스킬의 `scripts/inspect_video.py`로 프레임을 뽑아 보고, 아래 **장면 명세표**를 먼저 채워요. 템플릿을 고르는 건 그다음이에요.

| 보는 것 | 적는 것 |
|---|---|
| 범위 | 몇 초부터 몇 초까지, 만들 그림의 테두리, 뺄 것(진행자 · 앱 화면 · 원래 자막) |
| 배치 | 주인공 물체의 자리, 크기 비율, 간격, 겹침 |
| 글자 | 비슷한 글꼴, 굵기, 줄바꿈, 빽빽함, 대비 |
| 재질 | 배경, 채움, 테두리, 그림자, 깊이 |
| 움직임 | 처음 · 중간 · 끝 자세, 켜지는 순서, 빨라지고 느려지는 모양, 멈춰 있는 시간 |
| 내용 | 받은 글 그대로, 출처 있는 바꿈, 예시 숫자(실제 성과처럼 쓰지 않아요) |
| 증거 | 같은 순간의 참고 프레임과 결과 프레임 |

크게 훑은 뒤, 무언가 바뀌는 순간 근처는 촘촘히 다시 뽑아요.
참고 영상이 숫자 세기 · 선 긋기 · 차례로 켜기라면 그대로 따라 해요. 모든 것을 똑같은 "아래에서 스윽"으로 뭉개지 않아요.

### 4. 한 장면 먼저, 그다음 전체

대표 장면 하나와 짧은 움직임 시안을 먼저 뽑아 보고, 맞으면 전체로 늘려요.
움직임이 까다로우면 공식 HyperFrames 문서(Keyframes · Registry · Animation 등)를 그때그때 찾아 써요 — [공식 기능 지도](skills/hyperframe-reference-studio/references/upstream-capabilities.md).
공식 스킬 파일을 이 레포에 담거나 자동 설치하지는 않아요. 링크로 이어 둘 뿐이에요.

짤 때 지키는 것:

- **글꼴은 프로젝트 폴더 안에** 두고 `@font-face`로 불러요. 다운로드 폴더 같은 남의 경로에 기대지 않아요.
- **시간표는 끝이 있고 되감을 수 있게.** 렌더는 실시간 재생이 아니라 "3.2초로 감기 → 찍기"를 프레임마다 되풀이해요. 그래서 `setTimeout` · 현재 시각 · 무작위 값처럼 찍을 때마다 달라지는 것은 쓰지 않아요.
- **늦게 나오는 것이 처음에 번쩍 보이지 않게** 시작 상태를 맞춰 둬요.
- **끝에는 읽을 시간**을 남겨요.

### 5. 자막(SRT)이 있을 때

```text
1
00:00:00,000 --> 00:00:01,800
작은 생각 하나가

2
00:00:01,800 --> 00:00:03,600
하나의 장면이 되고

3
00:00:03,600 --> 00:00:05,400
당신의 이야기가 됩니다.
```

| 규칙 | 이 예에서는 |
|---|---|
| 블록 하나 = 장면 하나. 합치거나 쪼개지 않아요 | 장면 셋 |
| 글자 · 띄어쓰기 · 줄바꿈 · 문장부호를 그대로 | `당신의 이야기가 됩니다.` 마침표까지 |
| 시작 · 끝 시간을 그대로. 빈 구간도 그대로 | 첫 자막이 2초에 시작하면 0~2초는 빈 화면 |
| 전체 길이 = 마지막 자막의 끝 | 5.4초 |
| 움직임은 그 자막 시간 안에서 끝나요 | 사라지는 꼬리를 끝 시간 뒤로 늘리지 않아요 |
| 겹치는 자막은 숨기지 않고 알려요 | — |

**프레임 수가 딱 떨어지는지**도 봐요. 5.4초 × 30fps = 162프레임이라 괜찮아요.
끝이 `00:00:05,450`이면 5.45 × 30 = 163.5프레임이라 30fps로는 정확히 못 맞춰요. 이럴 때 AI는 자막 시간을 몰래 반올림하지 않고, 딱 맞는 다른 프레임 수(예: 60fps면 327프레임)를 고르거나 그 사실을 알려요.

자세한 규칙: [자막 시간 규칙](skills/hyperframe-reference-studio/references/srt-timing.md)

### 6. 검사 다섯 단계

| 단계 | 명령 | 보는 것 |
|---|---|---|
| ① 문법 | `hyperframes lint` | 장면 구조, 시간표 등록 |
| ② 순간 검사 | `hyperframes check --at 0,0.5,1,…` | 정한 순간들을 브라우저로 찍어 배치 · 글자 대비 · 움직임 약속(`index.motion.json`) |
| ③ 렌더 | `hyperframes render -o out.mp4` | 실제 MP4. 실패를 캡처 슬라이드쇼로 바꿔치지 않아요 |
| ④ 길이 | `ffprobe … out.mp4` | 길이 · 크기 · 프레임 수가 정한 값과 같은지 |
| ⑤ 눈으로 | `inspect_video.py out.mp4 --out review-1 --times 0,1,2,3,4,5.9 --expected-duration 6` | MP4에서 꺼낸 프레임: 글꼴, 잘림, 빈 화면, 전환, 마지막 멈춤 |

⑤번은 새 폴더(`review-1`)에 프레임 사진들, 한 장에 모아 본 `contact-sheet.jpg`, 길이 · SHA-256이 적힌 `frames.json`을 만들어요.
길이가 기대와 다르면 거기서 멈춰요. 이 스크립트는 프레임을 꺼낼 뿐 "예쁜지"는 판단하지 않아요 — 사진은 AI가(그리고 사람이) 직접 봐요.

### 7. 받는 것

- `out.mp4`와 고칠 수 있는 프로젝트 폴더
- 쓴 명령과 HyperFrames 버전
- 장면별 시간표(SRT를 줬다면 원본과 한 줄씩 대조)
- lint · check · ffprobe 결과와 직접 본 프레임
- 참고 영상과 다른 점, 바꾼 이유

"마음에 든다"(내 취향 승인)와 "검사를 통과했다"(기술 확인)는 따로 적어요.

## 직접 고치기 — 프로젝트 폴더 한눈에

`new_project.py`로 만든 폴더는 이렇게 생겼어요.

```text
my-video/
├── index.html          화면(HTML) + 시간표(GSAP) — 거의 여기만 고쳐요
├── index.motion.json   검사 약속: 무엇이 몇 초까지 보여야 하나, 화면 밖으로 나가면 안 되나
├── package.json        명령(setup · lint · check · render)과 고정 버전
├── package-lock.json
├── assets/
│   ├── fonts/          Noto Sans KR + 라이선스(OFL)
│   └── vendor/         npm run setup이 GSAP을 여기로 복사
├── scripts/setup-assets.mjs
├── LICENSE · NOTICE · THIRD_PARTY_NOTICES.md
└── out.mp4             npm run render 결과
```

`index.html`에서 볼 곳은 셋이에요.

```html
<!-- ① 영상 크기와 길이 -->
<div id="studio" data-composition-id="studio" data-width="1080" data-height="1920" data-duration="6">

<!-- ② 화면에 보이는 것 — 글은 여기서 바꿔요 -->
<section id="motion-panel" class="panel"> … <h2>움직임을 그리다</h2> … </section>

<script>
  // ③ 시간표 — 0.64초에 아래 48px에서 시작해 0.65초 동안 올라오며 나타나요
  timeline.fromTo('#motion-panel', { y: 48, opacity: 0 }, { y: 0, opacity: 1, duration: 0.65, ease: 'power3.out' }, 0.64);

  // 엔진이 이 이름(= data-composition-id)으로 시간표를 찾아 프레임마다 감아서 찍어요
  window.__timelines['studio'] = timeline;
</script>
```

고친 뒤에는 `npm run lint` → `npm run check` → `npm run render` → `ffprobe` 순서로 다시 확인해요.
`data-duration`을 바꿨다면 `package.json`의 `check --at` 순간들과 `index.motion.json`의 `duration`도 같이 맞춰요.

예제 시간표:

| 요소 | 나타나는 때 | 그다음 |
|---|---:|---|
| 머리말 · 제목 | 0.00–0.73초 | 6초까지 그대로 |
| 구도 패널 | 0.15–0.80초 | 그림이 4.15초까지 천천히 흔들리다 멈춤 |
| 움직임 패널 | 0.64–1.29초 | 경로가 1.25–4.05초에 그려짐 |
| 필름 패널 | 1.12–1.77초 | 필름 띠 · 재생 막대가 4.70초까지 |
| 바닥글 | 1.60–2.10초 | 6초까지 그대로 |

## 실제로 이렇게 만들었어요

두 편 모두 이 스킬과 같은 절차(로컬 HyperFrames → 검사 → MP4에서 프레임 꺼내 확인)로 만들었어요.
단계별 스크립트(`build.py` 등)는 그 작업용이라 이 레포에는 들어 있지 않아요. 나누고 검사하는 방법으로만 참고하세요.

### 100초 · 10장면 — 맨 위 GIF의 영상

| 순서 | 한 일 | 결과 |
|---|---|---|
| 1. 시안 먼저 | 참고 영상의 카드 모션을 **3초짜리 시안**으로 먼저 다시 만들어 "이 느낌이 맞다"를 받았어요(밝은 배경 · 흰 둥근 카드 · 파랑 · 보라 · 민트 · 차례로 등장 · 숫자 오르기) | 승인된 3초 시안 |
| 2. 재료 고정 | 경력 사례 10개의 글과 수치를 원본째 복사해 둬요. 영상 속 숫자는 모두 여기에 근거가 있어요 | `sources/` |
| 3. 시간 정하기 | SRT가 없어서 10장면 × 10초를 직접 정하고, 정했다고 적어 둬요 | `scenes.json` · `scenes.csv` |
| 4. 장면 만들기 | 스크립트가 장면별 HTML 10개와 100초 전체 시간표를 만들어요. 고칠 때는 스크립트를 고치고 다시 만들어요 | `compositions/` 10개 · `index.html` |
| 5. 검사 | lint 0 errors · 0 warnings → check **30순간**: 배치 문제 0 · 움직임 문제 0 · 글자 대비 141/141 → 렌더 전에 등장 순서를 사진으로 비교 | `check.log` · `review-motion/` |
| 6. 렌더 · 확인 | 3,000프레임 렌더 → ffprobe **100.000000** → 전체 디코딩 오류 0 → 장면 10개 + 전환 앞뒤까지 **37프레임**을 MP4에서 꺼내 봤어요 | `out.mp4` · `final-scenes/` · `final-transitions/` |

첫 렌더를 본 뒤 고친 것: 빠진 자산 경로, 카드 잘림, 아무것도 안 움직이던 애니메이션 대상, 숫자 · 성과 카드가 나오는 순서. 고치기 전 영상은 `qa-first-pass/`에 따로 두고 덮어쓰지 않았어요.

### 11분 30초 · 31장면 — 이력서 전체

같은 방식을 **이력서 한 편 전체**로 늘린 영상이에요(1080×1920 · 30fps · 20,700프레임 · 무음).

| 순서 | 한 일 | 남긴 것 |
|---|---|---|
| 1. 원문 고정 | 웹 페이지 본문을 JSON으로 떠 두고 SHA-256을 적어요. 원문이 바뀌면 바로 알 수 있어요 | 원문 스냅샷 JSON |
| 2. 장면 나누기 | 스크립트가 원문 68항목을 31장면에 배정해요. 긴 프로젝트는 세 항목씩 나눠요 | `content.json`(장면별 글 · 시작 · 길이 · 원문 대응) |
| 3. 빠짐 · 겹침 검사 | 원문 68항목이 각각 어느 장면에 들어갔는지 대조해요 | `coverage.json` |
| 4. 장면별 파일 | 장면마다 HTML을 따로 두고, 빌드 스크립트가 한 편으로 묶어요 | `compositions/` · `diagrams/` |
| 5. 검사 · 렌더 | lint → 31장면의 들어올 때 · 중간 · 끝(93프레임) 검사 → 렌더 → ffprobe → 전체 디코딩 → 증거 프레임 | `verification.json` · 검수 폴더 |
| 6. 웹에 올리기 | 다시 압축하지 않고 앞부분만 정리(faststart), 포스터는 실제 MP4의 5초 프레임, 장 목록 · 자막은 VTT | 영상 · 포스터 · `chapters.vtt` · `captions.vtt` |

두 편을 만들며 배운 것:

- **3초 시안부터.** 한 장면이 마음에 들 때까지 짧게 고치고, 그다음에 늘려요. 100초를 다 뽑고 나서 느낌을 바꾸면 처음부터 다시 해야 해요.
- **장면이 많으면 파일을 장면마다 나눠요.** "7번 장면 제목만 줄여 줘"처럼 고칠 곳을 콕 집어 말하기 쉽고, 한 곳을 고쳐도 나머지가 흔들리지 않아요.
- **큰 한글 글꼴은 맨 위 컴포지션에 한 번만** `@font-face`로 넣어요. 장면마다 넣으면 렌더 문서가 지나치게 커져요. 검사가 "글꼴이 2MB 인라인 한도를 넘는다"고 알려도, 글꼴 파일이 폴더 안에 있으면 렌더는 문제없어요.
- **결과물은 덮어쓰지 않아요.** 다시 뽑을 때는 새 폴더(새 작업 복사본)에서 해요. 앞 결과와 비교할 수 있어요.
- **원문이 바뀌어도 영상은 저절로 따라오지 않아요.** 스냅샷부터 다시 뜨고 다시 뽑아야 영상 · 원문 · 시간이 맞아요.
- **폴더째 보관해요.** `index.html` 하나만 옮기면 글꼴 · GSAP · 라이선스가 빠져요.

## 자주 묻는 것

**참고 영상과 똑같이 나오나요?**
보장하지 않아요. 배치와 움직임을 재서 다시 짜는 절차를 가르치는 스킬이에요. 글이 길어서 배치를 바꿔야 하면 "똑같이 만들었다"고 하지 않고 무엇을 바꿨는지 적어요.

**돈이 드나요?**
스킬과 HyperFrames는 무료이고 렌더는 내 컴퓨터에서 해요. AI 코딩 도구 요금만 따로예요. HeyGen의 유료 클라우드 렌더를 직접 고르면 그 비용이 붙어요.

**npm 설치 중에 캐시 권한 오류가 나요.**
`sudo`로 밀어붙이지 말고 프로젝트 안 캐시를 써요: `npm ci --cache ./.npm-cache`

**한글이 네모로 나오거나 다른 글꼴로 바뀌어요.**
글꼴 파일이 `assets/fonts/`에 있는지, `@font-face`의 경로가 프로젝트 기준인지 봐요. 폴더 전체가 함께 있어야 해요.

**남의 영상을 참고해도 되나요?**
보고 배우고 연습하는 건 괜찮아요. 다만 다시 만든 결과를 **공개로 배포**하려면 원래 그림 · 로고 · 글꼴 · 영상 · 소리에 대한 권리가 있어야 해요. HTML로 다시 그렸다고 권리가 생기지는 않아요.

## 확인된 것

2026-10-05, macOS(Apple silicon) · Node.js 22.12.0 · HyperFrames 0.8.121 · GSAP 3.15.0 · FFmpeg 9.0.2에서 확인했어요.

| 항목 | 결과 |
|---|---|
| 예제 MP4 | 1080×1920 · 30fps · 180프레임 · 6.000000초 · 무음 |
| lint | 0 errors · 0 warnings |
| check | 8순간 찍어 배치 문제 0 · 글자 대비 67/67 통과 |
| 도우미 테스트 | 6개 통과(복사 · 덮어쓰기 거부 · 바로가기 거부 · 길이 불일치 거부 · 잘못된 시각 거부 · 프레임 추출) |
| 공개 설치 | 로그인 없이 GitHub에서 설치 → 새 프로젝트 → 렌더까지 다시 6.000000초 |

도우미 테스트는 `python3 -m unittest discover -s tests -v`로 돌려요(FFmpeg 필요). [GitHub Actions 예시](docs/ci-example.yml)는 문서로만 두었고 켜 두지 않았어요. 자세한 기록은 [검증 기록(영문)](docs/VERIFICATION.md)에 있어요.

## 레포 구조

```text
hyperframe-reference-studio/
├── skills/hyperframe-reference-studio/
│   ├── SKILL.md                 스킬 본문(AI가 읽는 작업 지침)
│   ├── references/
│   │   ├── reference-match.md   참고 영상 읽는 법 · 장면 명세표
│   │   ├── srt-timing.md        자막 시간 규칙
│   │   ├── studio-demo.md       예제 안내
│   │   └── upstream-capabilities.md  공식 HyperFrames 문서 지도
│   ├── scripts/
│   │   ├── new_project.py       예제를 새 폴더로 복사(덮어쓰기 거부)
│   │   └── inspect_video.py     MP4 길이 확인 · 프레임 추출
│   ├── assets/studio-demo/      6초 예제 프로젝트
│   └── agents/openai.yaml       Codex 화면에 보이는 이름 · 설명
├── docs/                        검증 기록 · 예제 영상 · CI 예시
└── tests/test_helpers.py        도우미 테스트
```

## 라이선스

- 이 레포의 스킬 글 · 도우미 코드 · 예제 구성: [Apache-2.0](LICENSE)
- 들어 있는 Noto Sans KR 글꼴: SIL Open Font License 1.1
- npm으로 설치하는 GSAP: GSAP 자체 Standard License

자세한 출처는 [제3자 고지](skills/hyperframe-reference-studio/THIRD_PARTY_NOTICES.md)에 있어요.
HeyGen · HyperFrames · Manus · OpenAI · Anthropic의 공식 제품이 아닌 독립 프로젝트예요. 엔진과 공개 기술 문서는 HyperFrames 쪽 것이에요.
