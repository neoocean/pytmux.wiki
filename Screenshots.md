# pytmux 화면 갤러리

pytmux 본체와 기본 제공 플러그인들의 주요 화면을 한눈에 모았습니다. 모든 스크린샷은
**실제 클라이언트를 헤드리스로 운전해 자동 생성**합니다(`python3 scripts/gen_screenshots.py`)
— 수작업 캡처가 아니라 코드가 그리는 실제 프레임입니다.

> 처음 쓰신다면 [[User-Manual]], 플러그인을 만들려면
> [[Plugin-Authoring-Guide]] 를 보세요.

---

## 1. 한 터미널, 여러 패널

하나의 터미널을 패널로 나눠 씁니다. **활성 패널은 파란 테두리**, 비활성은 회색이고
경계는 인접 패널과 `┬┴├┤` 로 이어집니다. 닫아도 셸은 백그라운드 데몬이 들고 있어
다시 붙으면 그대로 이어집니다.

![좌우 분할 — 활성 패널 파란 테두리](images/02-split-lr.svg)

![중첩 분할 — 세 패널이 ┬┴├┤ 경계로 연결](images/03-split-nested.svg)

한 패널만 전체화면으로 키우는 **줌**(상태줄에 `Z`):

![줌 — 한 패널 전체화면](images/04-zoom.svg)

---

## 2. 탭

최상위는 **탭**입니다. 탭이 하나여도 상단 탭바(+ 마지막 탭 오른쪽 `[+]`)가 나오고,
활성 탭은 아래 콘텐츠와 **노트북 탭 모양**으로 이어집니다. 드래그·명령으로 재정렬합니다.

![여러 탭 + 이름변경](images/08-tabs-multi.svg)

`ESC` → `Tab` **탭 스위처** — 목록에서 골라 전환합니다. 원격(`⇄`) 탭은 **분홍**,
고정 탭의 `*` 는 경고색, 패널 2개 이상 탭 밑엔 **패널 줄**(`Enter` = 그 패널로).
`↑↓` 끝에서 순환, `Home`/`End`/`PgUp`/`PgDn` 지원.

![탭 스위처 — 원격 분홍·핀 경고색·패널 줄](images/49-tab-switcher.svg)

---

## 3. 외우지 않아도 되는 조작 — 메뉴 · 명령 프롬프트

단축키를 다 외우지 않아도 **우클릭 메뉴**(또는 `prefix Enter`)와 **명령 프롬프트**
(`prefix :`)로 거의 모든 동작을 할 수 있습니다. 명령 프롬프트는 입력하는 동안
**고스트 자동완성**으로 다음 글자를 제안합니다.

![메뉴 (prefix Enter / 우클릭) — 자주 쓰는 항목 + 패널/레이아웃/탭 그룹](images/05-menu.svg)

![메뉴 서브메뉴 — 그룹을 펼친 모습](images/36-menu-submenu.svg)

![명령 프롬프트 — 고스트 자동완성](images/06-command-prompt.svg)

`?`(또는 `help`)로 여는 **명령 목록 팝업** — 카테고리 탭·검색·스크롤:

![명령 목록 팝업 — 카테고리·검색](images/17-command-popup.svg)

---

## 4. 스크롤백 · 네트워크 상태

copy-mode 로 따로 들어가지 않아도 패널 위에서 **휠을 올리면 바로 지난 출력**을 봅니다
(패널마다 독립).

![스크롤백(복사 모드) — 지난 출력](images/15-scrollback.svg)

클라↔서버 IPC 지연이 커지면 패널 외곽선을 **빨간색**으로 알리고, 고착되면 실행 중
셸/Claude 를 죽이지 않고 IPC 만 다시 세워 회복합니다.

![네트워크 degraded — 외곽선 빨강](images/16-degraded.svg)

---

## 5. 원격 pytmux 탭 어태치 — 분홍 탭·분홍 외곽선

ssh 안에서 pytmux 를 또 띄우는 중첩 대신, 다른 머신의 pytmux 탭을 **이 pytmux 의 탭바로
그대로** 가져옵니다(`remote-attach <host>`). 원격 탭은 `⇄host:이름` **분홍 탭**으로
병합되고, 그 탭을 보는 동안 **패널 외곽선까지 분홍**이라 로컬과 한눈에 구분됩니다. 원격
셸에서 그냥 `pytmux` 를 쳐도 바깥 pytmux 가 자동으로 어태치합니다(`nest-auto-attach`, 기본 ON).

![원격 pytmux 탭 어태치 — 분홍 탭바(⇄remote:cmd)·분홍 패널 외곽선](images/34-remote-attach.svg)

> 전제는 키 인증 또는 ControlMaster 설정이며, 원격 실행은 바깥 remote-attach 로 자동 승격됩니다.

---

## 6. 작업 보존 재시작

`restart-server`/`restart-all` 은 열린 패널의 **셸·실행 중 프로그램·스크롤백을 살린 채
코드만 새 이미지로 교체**합니다(제자리 re-exec). `restart-check` 드라이런으로 먼저
안전을 점검합니다.

![restart-check 드라이런 — 작업보존 재시작 안전점검](images/21-restart-check.svg)

---

## 7. 플러그인

아래 기능은 모두 `pytmuxlib/plugins/<name>/` 디렉토리 하나로 응집된 **플러그인**입니다.
디렉토리를 지우면 그 기능이 명령·자동완성·렌더 어디에도 안 나타나고 조용히 사라집니다
(**delete-to-disable**). 만드는 법은 [[Plugin-Authoring-Guide]].

### 🕐 clock — 큰 블록 시계

패널 전체를 큰 블록 시계로 덮습니다(`:clock-mode`, 상태줄 시각 클릭, `prefix t`). 뒤
패널 출력은 흐리게(dim) 유지됩니다.

![시계 모드 — 큰 블록 시계](images/18-clock.svg)

### 📅 calendar — 큰 달력

패널을 이번 달 달력으로 덮고 오늘을 강조합니다(`:calendar-mode`, 상태줄 날짜 클릭).
패널이 충분히 크면 자동으로 블록-숫자 달력이 됩니다.

![큰 달력 오버레이 — 블록-숫자, 오늘 강조](images/09-calendar.svg)

### 🗂️ ncd — 디렉토리 트리 (Norton Change Directory 풍)

`:ncd`(별칭 `nc`)로 루트→cwd 까지 펼친 디렉토리 트리를 띄웁니다. ↑↓ 탐색·이름 타이핑
즉시 찾기·Enter 로 그 디렉토리로 `cd`·⇧Enter/^O 로 새 패널에서 열기.

![ncd 디렉토리 트리 — DOS 블루 패널, 루트→cwd 펼침](images/27-ncd.svg)

### 한/영 ime-indicator — IME 상태 배지

화면 우상단에 현재 입력기(한/영) 상태를 작은 배지(`[한]`/`[EN]`)로 표시합니다. macOS 는
OS 입력소스를 실측해 **입력 없이도 즉시** 따라옵니다.

![IME 한/영 배지 — 우상단 [한]](images/33-ime.svg)

### 🤖 claude-code — Claude Code 통합

실행 중인 Claude Code 의 상태(대기 `○`/처리중 `◐`/리밋 `⊘`)·토큰·컨텍스트를 추적하고,
권한모드 선택·전송 에러 자동 재시도·자동 문서화 등을 제공합니다.

![Claude Code 실행 — 상태 아이콘·토큰](images/22-claude-real.svg)

권한모드 footer 클릭 → 선택 팝업(auto/default/plan):

![권한모드 선택 팝업](images/13-perm-mode.svg)

Claude 설정 팝업(`claude-settings`) — 옵트인 보조 동작 토글·장기 턴/반복 경고 임계:

![토큰 절감 설정 팝업](images/23-token-saver.svg)

토큰 사용량(`token-log`) — 노트북 탭(기간/계정/세션/한도/대사/경고)+서브옵션+요약줄.
한 번에 한 차원만 보이는 2026-06-12 재설계:

![토큰 사용량 팝업 — 일별 뷰](images/24-token-log.svg)

시간 뷰 — 시각별 세션 5h 한도 누적%를 초록/노랑/빨강 **계단식 가로 막대**로, 옆에 주간
(1w%) 열을 둡니다(권위 `/usage` 실측을 시각 단위로 조인):

![토큰 팝업 — 시간별 5h 한도 계단식 막대](images/37-token-log-hour.svg)

한도 뷰 — `/usage` 막대(세션 5h·주 전체·주 Sonnet)·현재 창 추정 Σ·다음 리셋 블록-숫자
카운트다운을 한 탭으로 통합:

![토큰 팝업 — 한도(/usage) + 리셋 카운트다운](images/38-token-log-limit.svg)

### 📝 claude-prompt-history — 프롬프트 히스토리

Claude 패널에 입력한 프롬프트를 시간순으로 모아 팝업(`prompt-history`, 별칭 `prompts`·`ph`)
으로 보거나, `:` 작성 중엔 직전 프롬프트를 미리보기로 띄웁니다.

![프롬프트 히스토리 팝업 — 시간순](images/31-prompt-history.svg)

### 📊 claude-token-usage-view — 사용 한도 + 리셋 카운트다운

`usage-view` 로 Claude 사용 한도 막대(% 우측정렬)와 다음 리셋까지 블록-숫자 카운트다운을
한 화면에 보여줍니다.

![usage-view — 한도 막대 + 리셋 카운트다운](images/30-usage-view.svg)

### 🧾 p4-show-submitted-changelists — 퍼포스 CL 목록

`p4changes`(별칭 `submitted`)로 현재 패널 cwd 의 퍼포스 설정 그대로 submitted CL 목록을
풀스크린으로 띄웁니다. ↑↓ 스크롤·Enter 로 `p4 describe` 상세 팝업.

![submitted CL 목록 — 풀스크린, CL/시각/사용자/설명](images/32-p4changes.svg)

목록에서 CL 하나에 **Enter** 를 누르면 그 위로 `p4 describe` 상세 팝업이 올라옵니다 —
제목에 `@CL`, 본문에 변경 설명과 영향 파일 목록(↑↓·PgUp/PgDn 스크롤, Esc 로 목록 복귀).

![p4changes 상세 — CL 에 Enter → p4 describe 팝업](images/35-p4-describe.svg)

### 🔄 claude-resume — Claude 세션 리줌 피커

`claude-resume`(별칭 `claude-sessions`·`cr`)로 이 머신의 Claude Code 세션 목록을 모달로
띄워, 하나를 골라 **새 탭에서 `claude --resume` 으로 이어** 엽니다. 각 행은 수정시각 ·
프로젝트 · AI 생성 제목 3열이고, ↑↓ 로 고른 뒤 Enter(또는 클릭)로 리줌합니다.

![claude-resume 리줌 피커 — 시각·프로젝트·AI 제목 3열](images/39-claude-resume.svg)

### 🧱 blocks — 명령 블록 · 스티키 프롬프트 바 · 요약 판

셸 통합(OSC 133)이나 Claude 턴으로 「명령 하나 + 그 출력」을 블록으로 압니다. 위로 굴리면 패널 첫 줄에
지금 보는 출력의 명령이 `▲` 띠로 붙고, 띠를 누르면 그 프롬프트로 건너뜁니다.

![스티키 프롬프트 바 — 위로 굴린 패널 첫 줄의 ▲ ./build.sh](images/53-blocks-sticky.svg)

`summary` 는 블록 목록을 결과 표식(`ok`·`err` …) · 명령 · 작업 디렉토리로 한 판에 보여 줍니다.

![블록 요약 판 — ok·err 표식과 명령·작업 디렉토리](images/54-blocks-summary.svg)

### 그 밖의 플러그인 (전용 화면 없음)

화면 없이 동작하거나 다른 화면을 거드는 플러그인입니다.

- **rec** — `capture-output`(별칭 `capture-toggle`)으로 패널의 raw PTY 출력을 **무손실로
  기록**합니다(Claude 화면 문구 분석용, 깃헙 배포 기본 off).

---

> 이 갤러리의 스크린샷을 다시 만들려면: `python3 scripts/gen_screenshots.py`(전체) 또는
> `python3 scripts/gen_screenshots.py <필터>`(예: `31-prompt-history`). 새 장면을 추가하면
> 같은 생성기에 등록하세요(수작업 캡처 금지).
>
> **Claude 컷(11·13·22)은 따로입니다** — `python3 scripts/gen_screenshots.py claude-suite`.
> 합성 픽스처가 아니라 **진짜 `claude` 를 한 세션 띄워** 운전하므로 **실 API 호출**이
> 일어나고(그래서 무인자 전체 생성에서 제외됩니다) **실 계정 화면**이 그대로 찍힙니다.
> 모델은 촬영 시점 기본값을 따라가지 않도록 생성기가 고정합니다(`_SHOT_CLAUDE_MODEL`).
>
> ⚠️ **공개 전 렌더해서 눈으로 확인하세요 — 특히 위 라이브 컷.** SVG 는 글자를 벡터
> path 로 굽기 때문에 구운 뒤엔 **grep 이 무력**합니다 — 리댁션이 놓친 실 경로·링크·계정이
> 그대로 굳어도 텍스트 검색으로는 안 잡힙니다(실제로 라이브 컷에 실 세션 링크가 구워져
> 공개된 적이 있고, 육안 확인으로 발견했습니다). 생성·리댁션 규칙과 절차는
> [[Contributing]] 의 "스크린샷" 절이 정본입니다.
