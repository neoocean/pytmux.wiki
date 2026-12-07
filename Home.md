# pytmux 위키

**pytmux** 는 Python/Textual 기반의 tmux 유사 터미널 멀티플렉서입니다. 단일 서버(데몬)–
다중 클라이언트 구조로 동작하며 **Windows·macOS·Linux** 를 모두 네이티브로 지원하고,
Claude Code 토큰 추적/절감과 ssh 원격 페더레이션을 내장합니다.

![첫 실행 화면](images/01-first-run.svg)

## 시작하기

```bash
pip install -r requirements.txt
python3 pytmux.py
```

커밋 전 전체 테스트: `python3 tests/run.py` → 요약줄에서 `N passed, 0 failed` 확인.

## 문서 안내

### 소개 · 사용
- **[[Project-Overview]]** — 프로젝트 소개, 핵심 특징, 아키텍처 한눈에
- **[[User-Manual]]** — 유저 매뉴얼(키 바인딩·명령·패널/탭/레이아웃·Claude 연동·원격)
- **[[Settings-Popup]]** — 통합 설정 팝업(`:settings`) 사용법
- **[[Single-Session-Model]]** — 단일 세션 모델을 채용한 이유

### 기능 (옛 «플러그인» — 2026-12 에 개념 제거, 기능은 본체로)
- **[기능 안내(소개 사이트)](https://pytmux.woojinkim.org/guide/features)** — 기본 제공 기능별 사용법
- 옛 기록(역사): [[Plugin-System]] · [[Plugin-Authoring-Guide]]

### Claude Code 기능
- **[[Claude-Code-Plugins]]** — Claude Code 관련 기능 모음 + 설계 철학(습관 유지 범위 내 결정론적 토큰 과사용 완화, 비결정론적 억제 로드맵)
- 심층 개발 가이드: [[Dev-Guide-claude-code]] · [[Dev-Guide-claude-token-usage-view]] · [[Dev-Guide-claude-prompt-history]] · [[Dev-Guide-claude-resume]]

### 플랫폼 · 성능
- **[[Why-pytmux-on-Windows]]** — Windows에서 tmux 대신 pytmux를 만든 이유
- **[[Platform-Differences]]** — macOS와 Windows 동작 차이
- **[[Performance-Benchmarks]]** — 퍼포먼스 벤치마크 보고서

### 품질 · 보안
- **[[Code-Review]]** — 코드 리뷰 결과(요약)
- **[[Code-Review-Report]]** — 코드 리뷰 보고서 전문(상세)
- **[[Security-Audit]]** — 보안 감사 결과(정적 감사 + 런타임 레드팀)

### 리뷰·분석 보고서
- **[[Performance-Review]]** — 성능 리뷰 보고서
- **[[Feasibility-Studies]]** — 타당성 검토 모음
- **[[Design-Tradeoffs-and-Investigations]]** — 설계 트레이드오프와 조사

### 연혁
- **[[Development-History]]** — 시작부터 지금까지 발전 과정

---

> 이 위키의 모든 스크린샷은 실제 클라이언트를 헤드리스로 운전해 자동 생성한
> 벡터 이미지입니다 — 수작업 캡처가 아니라 코드가 그리는 실제 프레임입니다.
