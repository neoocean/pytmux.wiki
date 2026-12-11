# Claude Code 기능

> **⚠ 2026-12 에 «플러그인» 개념이 제거됐습니다.** 아래 기능은 모두 그대로이고 pytmux 본체의
> 기능으로 들어왔습니다(`:plugins` 화면·`pytmuxlib/plugins/` 디렉토리·delete-to-disable·훅 계약은
> 더 이상 없습니다). 기능별 사용법은 [기능 안내](https://pytmux.woojinkim.org/guide/features) 를
> 보세요. 옛 플러그인 스위치는 개별 설정 항목으로 처음 시작할 때 한 번 옮겨집니다(`exit-bang` ·
> `prompt_history_bar` · `namesync_auto` · `ime_show` · `shell_integration` 등).
>
> **⚠ 2026-12 에 pytmux 가 토큰을 직접 세던 기능을 모두 걷었습니다.** 사용량은 Claude Code 의
> `/usage` 와 상태줄의 사용량 배지로 봅니다(아래 «은퇴한 것»).

pytmux 패널 안에서 돌아가는 [Claude Code](https://claude.com/claude-code) 세션을 **감시·보조**하는
기능을 한곳에 모은 개요 페이지입니다.

---

## 기능별 소개

### claude-code — Claude Code 통합(상태 감시 · 사용량 배지 · 보조 자동화)

Claude 패널 화면을 읽어 상태(대기 `○` / 처리중 `◐` / 한도 멈춤 `⊘`)를 탭에 표시하고, 상태줄
좌하단에 **모델 배지 · `ctx:N%` · 한도 배지**(`12%/5h · 33%/주 사용`)를 붙입니다.

![실제 Claude Code가 pytmux 패널에서 실행 중](images/22-claude-real.svg)

**사용량 배지**

- 한도 값은 Claude Code 의 `/usage` 화면이 읽는 것과 같은 **Anthropic OAuth 사용량 API** 한
  곳에서 옵니다. Claude 패널이 처음 보일 때 한 번, 그 뒤 Claude 를 쓰는 동안 1분마다 다시 읽습니다.
- 배지를 누르면(또는 `claude-usage` · 별칭 `usage`, esc 하단 동선의 «사용량» 칸) 지금 다시
  읽습니다. 화면은 열리지 않습니다.
- `ctx:N%` 는 Claude 화면 아래쪽의 컨텍스트 표기를 그대로 읽은 값이고, 모델 배지는 **표시만**
  합니다(모델은 Claude Code 의 `/model` 로 바꿉니다).
- 사용량 API 를 아예 끄려면 서버를 띄우기 전에 `PYTMUX_CLAUDE_USAGE_API=0`.
- 한도에 걸리면 그 탭에 `⊘` 가 붙고 사용자 훅 이벤트 `claude-limit` 이 한 번 돕니다.

**보조 자동화(옵트인)** — 저마다 같은 이름의 명령과 `:settings` 의 Claude 줄에서 켜고 끕니다.

- `prompt-clear` — 응답 완료마다 진행상황 문서화 + `/clear`.
- `claude-auto-yes`(기본 off) — auto 모드 yes/no 에 이미 선택된 «Yes» 만 확정.
- `claude-auto-redraw`(기본 off) — 화면 깨짐 자동 완화.
- `claude-detail`(별칭 `plan-detail`) — 마지막 플랜 전문 · 막힌 호출 사유.

Claude가 그리는 권한모드 footer를 클릭하면 auto/default/plan 선택 팝업이 열립니다. (새 세션은 Claude Code 2.1.284 부터 auto 모드로 시작합니다 — 다른 모드로 고정하려면 `permissions.defaultMode`.)

![권한 모드 선택 팝업](images/13-perm-mode.svg)

`/rc` 슬래시 명령으로 켜지는 **원격 제어**는 화면 표시를 클릭해 정보 팝업에서 `[r]`로 토글합니다. 새 세션마다 원격 제어를 자동으로 켜려면 Claude Code 설정 `remoteControlAtStartup: true` 를 씁니다.

![원격 제어 팝업 — [r]로 /rc 토글](images/25-remote-control.svg)

→ 심층 개발 가이드: [[Dev-Guide-claude-code]]

---

### claude-prompt-history — 프롬프트 히스토리 미리보기·점프

Claude 패널에 입력한 프롬프트들을 시간순으로 기록하고 **미리보기·검색·점프**합니다. 평소엔 아무것도 그리지 않고, 필요할 때만 transient하게 나타납니다(제거된 단일행 스티키 헤더를 대체).

![prompt-history 쇼케이스](images/plugin-prompt-history.svg)

**세 가지 표면**

- **추적** — Enter 제출 시 한 항목으로 확정·영속(멀티라인도 한 항목, 제어 시퀀스·연속 중복 제외, 패널당 최근 200개).
- **transient 미리보기** — `:` 명령으로 `prompt-history`를 작성하는 동안만 대상 패널 외곽선 위에 직전 프롬프트를 1~3행 오버레이.
- **팝업·점프** — 팝업에서 ↑↓로 이전 프롬프트를 고르고 Enter로 **그 프롬프트가 입력됐던 스크롤백 위치로 점프**(텍스트 검색 기반, 코어 무수정).

![프롬프트 히스토리 팝업](images/31-prompt-history.svg)

**사용법** — `prompt-history`(별칭 `prompts`·`ph`)로 팝업, `prompt-history-lines <1-3>`(별칭 `ph-lines`)로 미리보기 행수 설정(영속). 팝업 안에서 `↑↓`/`Home`/`End`/`PgUp`/`PgDn` 선택 · `Enter` 점프 · `+`/`-` 행수 조정 · `Esc` 닫기.

→ 심층 개발 가이드: [[Dev-Guide-claude-prompt-history]]

---

### claude-resume — 이 머신의 Claude 세션 리줌 피커

이 머신의 Claude Code 세션 목록을 보여 주고, 하나를 골라 Enter하면 **새 탭을 열어 그 세션을 리줌**합니다. 세션 파일은 서버 측에 있으므로 열거·리줌을 서버에서 수행해 remote-attach 안전성과 새 탭 패널 id 경쟁을 회피합니다. 셸로 주입하는 세션 id는 위생 검사(영숫자/`.-_`만 허용)를 거쳐 셸 인젝션을 막습니다.

![Claude 세션 리줌 피커](images/39-claude-resume.svg)

**사용법** — `claude-resume`(별칭 `claude-sessions`·`cr`). 피커에서 `↑↓` 탐색 · `Enter` 새 탭에서 리줌 · `Esc` 닫기. 선택한 세션의 원래 디렉토리에서 새 탭이 열리고 `claude --resume <id>`가 주입됩니다.

→ 심층 개발 가이드: [[Dev-Guide-claude-resume]]

---

## Claude Code 가 스스로 하게 된 것 (걷은 기능)

아래 기능은 Claude Code CLI 가 같은 일을 직접 하게 되어 pytmux 에서 걷었습니다(2026-10). 둘이 함께 있으면 서로 방해하기 때문입니다 — 예를 들어 CLI 가 리셋을 기다리는 동안 pytmux 가 `continue` 를 치면 CLI 의 대기가 끝나 버립니다.

| 걷은 pytmux 기능 | 이제 Claude Code 에서 |
|---|---|
| 한도 자동 재개(`auto-resume`·`prefix R`·`AR` 배지·`⏳` 카운트다운) | `autoContinueAtUsageLimit`(2.1.234+, 기본 on · `/config` 의 "Continue automatically at usage limit") |
| 시작 규칙 주입(`claude-rules`) | SessionStart 훅으로 컨텍스트 추가(턴을 쓰지 않음) · 늘 지킬 규칙은 `CLAUDE.md` |
| 새 세션 자동 셋업(`auto-launch`)·idle 권한모드 자동 전환(`claude-auto-mode`)·`/rc` 메뉴 자동 Esc | 2.1.284 부터 대화형 세션이 auto 모드로 시작(`permissions.defaultMode` 로 바꿈) · 원격 제어 자동 연결은 `remoteControlAtStartup: true` |
| 피드백 문구 숨김(`claude-disable-feedback` 플러그인) | `spinnerTipsEnabled: false`(시작 팁) · `feedbackSurveyRate: 0`(세션 평가 배너) — [[Dev-Guide-claude-disable-feedback]] |

> Claude Code 는 **원격 제어 세션**이거나 리셋이 **24시간 넘게** 남았을 때는 대기를 스스로 시작하지 않습니다. 그때는 `/rate-limit-options` → "Wait here, then continue automatically" 를 고릅니다.

권한모드 footer 팝업(수동 선택)과 원격 제어 수동 토글은 그대로 남아 있습니다. 전송 에러 뒤 «계속» 을 대신 넣던 자동 재시도(`auto-retry`)는 2026-12 에 걷었습니다 — 전송 오류는 Claude Code 가 스스로 몇 번 재시도합니다.

## 은퇴한 것 (2026-12)

pytmux 가 토큰을 직접 세던 기능을 걷었습니다. Claude Code 가 사용량 화면(`/usage`)·모델
전환(`/model`)·한도 뒤 이어 가기를 스스로 하게 되어, 같은 일을 하던 pytmux 쪽 기능을 정리했습니다.

- 토큰 사용량 팝업(기간 · 세션 · 머신 · 한도 · 경고 탭), 한도 막대 팝업, 리셋 카운트다운 화면
  (옛 claude-token-usage-view 기능)
- 모델 · 컨텍스트 고르개
- 여러 머신 사이 토큰 동기화와 동기화 서버
- 전송 에러 뒤 «계속» 자동 입력, 세션이 끝날 때의 토큰 요약, Claude 설정 팝업, 장기 턴 · 반복 루프 경고
- 토큰 회계와 토큰 DB, 계정 수동 지정, 토큰 진단 로그

옛 명령을 치면 한 릴리스 동안 «이 기능은 은퇴했습니다» 안내로 답합니다. 디스크에 남은 토큰 DB
(`pytmuxlib/claude/db/` 또는 `<PYTMUX_HOME>/db` 의 `claude-tokens.db`)는 지우지 않았습니다 —
pytmux 는 더 읽지도 쓰지도 않으니 필요 없으면 손으로 지웁니다.

## 관련 문서

- [[User-Manual]] — 전체 사용자 매뉴얼(§11 Claude Code 연동 포함)
- [[Project-Overview]] — pytmux 프로젝트 개요
- [[Plugin-System]] — 옛 플러그인 구조(역사)
