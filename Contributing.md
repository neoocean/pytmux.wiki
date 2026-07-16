# 기여/작업 규칙 (pytmux)

이 디렉토리(`scripts/pytmux`)에서 작업할 때 따르는 규칙이다.

## 커밋 규칙 (필수)

1. **의미 있는 변경마다 커밋한다.** 하나의 논리적 변경(기능 추가, 버그 수정,
   문서 변경, 리네임 등)이 완성되면 그 단위로 커밋한다. 여러 무관한 변경을
   한 커밋에 섞지 않는다.

2. **커밋 메시지에 무엇을 했는지 상세히 기입한다.** 다음을 포함한다:
   - 한 줄 요약(맨 윗줄). 가능하면 `[scripts/pytmux] <영역>: <요약>` 형식.
   - 변경의 배경/이유, 구체적으로 추가·수정·삭제한 내용, 영향받는 파일 목록.

### 권장 절차 예시

```sh
# 1) 변경 파일 스테이징
git add docs/FOO.md

# 2) 상세 메시지(요약 + 본문)를 담아 커밋
git commit

# 3) 원격에 푸시 (해당하면)
git push
```

## Perforce 미러에 함께 게시할 때

이 저장소는 git 과 별개로 **Perforce 미러**를 함께 쓴다(코드 변경은 양쪽에 올린다).
p4 를 안 쓰는 기여자는 이 절을 건너뛰어도 된다 — git PR 만으로 충분하다.

p4 의 "열림(open)"은 브랜치가 아니라 **워크스페이스 전역 상태**라, 한 클라이언트를
여러 작업(사람/세션)이 공유하면 남의 작업 파일이 내 changelist 로 흘러든다. 특히
**changelist 를 만드는 것만으로 딸려온다** — `p4 change -o | p4 change -i` 는 스펙의
`Files:` 에 **default changelist 에 열린 파일이 전부** 실려 새 CL 로 끌려 들어간다
(`created with N open file(s)` 가 그 신호). 확인 없이 submit 하면 **남의 작업을 대신
올린다**(실제로 반복 발생).

그러니 **제출 직전** 부정 게이트를 돌리고, 0 이 아니면 멈춘다:

```sh
# 내 프로젝트 밖 파일은 default 로 추방(빈 입력이어도 안전)
p4 opened -c <CL> | sed 's/#.*//' | grep -v "/pytmux/" | xargs p4 reopen -c default

# 0 이어야 제출한다
p4 opened -c <CL> | grep -vc "/pytmux/"
p4 submit -c <CL>
```

같은 파일을 동시에 편집했을 수 있으니, 텍스트 파일은 `p4 diff` 의 hunk 가 **내 것만**
인지도 함께 본다(`git diff` 와 대조).

## 코드/문서 규칙

- 설계 변경은 먼저 `docs/DESIGN.md` 에 반영한 뒤 구현한다.
- 진입점은 `pytmux.py`(얇은 진입점), 구현은 `pytmuxlib/` 패키지.
- 의존성은 `requirements.txt` 에 명시한다.

## 보안 규칙

새 코드는 다음 보안 규칙을 지킨다.

- **민감 파일은 `ipc.open_private`(0600) 로 연다** — 화면 내용·토큰·캡처 등이 담기는
  영속/로그 파일을 `open(...,"w")` 로 만들면 umask(0644)로 다른 로컬 사용자가 읽을 수 있다.
- **서버 첫 메시지 핸들러는 인증을 전제한다** — `handle_client` 의 토큰(F1)·피어 UID(F2)
  검증을 우회하는 새 진입점을 만들지 않는다. 새 `control`/`cmd` 액션도 같은 신뢰 경계 안.
- **클라이언트는 서버 데이터를 실행하지 않는다** — 서버에서 받은 메시지를 `_run_command`/
  셸/`eval` 로 흘리지 않는다(표시 전용). 명령은 로컬 설정·사용자 입력에서만.
- **외부 명령은 argv 리스트로** 실행한다(`shell=True`/`os.system` 금지). 셸 실행이 의도된
  기능(popup/pipe/run-shell)이면 접근 통제로 보호하고 그 사실을 주석에 남긴다.
- **클라 입력 필드는 검증한다** — 치수는 `protocol.clamp_dim`, base64/JSON 디코드는 예외
  가드로 감싼다.

## 스크린샷 (이미지 생성)

`docs/image/` 의 스크린샷 SVG 는 **수작업 캡처가 아니라** `scripts/gen_screenshots.py` 가
실 클라이언트를 헤드리스로 운전해 SVG 로 생성한다(`docs/image/*.svg`). 사용법은 그
스크립트의 docstring 참고.

- UI(테두리색·상태줄·팝업·탭바 등)나 매뉴얼 장면을 바꿨으면 **커밋 전에 재생성**한다:
  ```bash
  python3 scripts/gen_screenshots.py            # 결정적 장면 전체 재생성 → docs/image/*.svg
  python3 scripts/gen_screenshots.py 14-info    # 이름 매칭 장면만
  python3 scripts/gen_screenshots.py claude-suite  # 라이브 Claude 컷 4개(11/12/13/22, 실 API 호출)
  ```
  (Windows 박스에선 `python3` 대신 `py` — 예 `py scripts/gen_screenshots.py`.)
- 저장 직후 `_redact_svg` 가 (1) 계정 PII(이메일·환영 배너 이름·실 사용자명/호스트명),
  (2) 실 세션 ID(`/remote-control` 이 띄우는 `…/code/session_…` 링크), (3) 한글 등 와이드
  문자 자간 보정(Rich `textLength` 버그 교정)을 자동 적용한다.
- **다만 리댁션을 믿고 grep 으로 확인하면 안 된다.** SVG 는 모든 글자를 벡터 path 로
  굽기 때문에(폰트 비의존), 구운 뒤엔 **텍스트 검색이 아예 무력**하다 — grep 이 조용한
  것은 아무 증거가 못 된다. 리댁션은 굽기 **이전** `<text>` 단계에서만 통하므로, 새로
  새는 문자열(실 경로·링크·계정)은 거기서 못 잡으면 그대로 굳는다. 그래서 **실 데이터가
  보이는 장면(특히 라이브 Claude 컷)은 공개 전 반드시 렌더해 눈으로 확인**한다. 실제로
  라이브 컷에 실 세션 링크가 구워져 공개돼 있던 적이 있다(육안 확인으로 발견).
- 시계·호스트명 등 환경값은 실제값이 박혀 그 부분만 diff 가 날 수 있다(무해).

## 테스트

- 변경 후 **커밋 전에** 헤드리스 테스트를 돌린다: `python3 tests/run.py`
  (Windows 박스에선 `py tests/run.py`). 화면/터미널 없이 전체 동작 검증, 종료 코드 0 = 통과.
- 동작을 바꾸거나 버그를 고치면 `tests/` 에 회귀 테스트를 추가한다. 화면 검증은
  `harness.pane_text()` 나 `app.view._cells`/`render_line` 의 텍스트 비교로 한다.
