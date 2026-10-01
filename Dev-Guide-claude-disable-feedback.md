# 개발 가이드: claude-disable-feedback 플러그인 (걷음)

> **이 플러그인은 2026-10 에 pytmux 에서 걷었습니다.** 옛 링크가 깨지지 않도록 이 안내만 남겨 둡니다.

## 무엇을 했나

Claude Code 가 화면에 띄우는 피드백 권유 문구 두 가지를 **폭을 유지한 채 공백으로 덮어** 화면에서 가렸습니다.

1. **시작 팁** — `Tip: Use /feedback to help us improve!`
2. **세션 평가 배너** — `How is Claude doing this session? (optional)` 와 그 아래 평가 옵션 줄

키는 주입하지 않고 표시만 가리는 단일 훅(`server_filter_rows`) 플러그인이었습니다.

## 왜 걷었나

이제 Claude Code CLI 의 설정이 같은 일을 직접 합니다. 문구를 글자 일치로 찾아 덮는 방식은 문구가 바뀌면 조용히 빗나가지만, CLI 설정은 그 표면 자체를 띄우지 않습니다. 플러그인 디렉토리를 지운 것만으로 기능이 사라졌습니다(**delete-to-disable**). `server_filter_rows` 훅 계약은 코어에 그대로 남아 있습니다.

## 대신 이렇게 끕니다

Claude Code 설정(예: `~/.claude/settings.json`)에 두 값을 둡니다.

```json
{
  "spinnerTipsEnabled": false,
  "feedbackSurveyRate": 0
}
```

- `spinnerTipsEnabled: false` — 시작 팁(`/feedback` 권유 포함)을 띄우지 않습니다. 팁 전체가 꺼집니다.
- `feedbackSurveyRate: 0` — 세션 평가 배너를 띄우지 않습니다.

## 관련 문서

- [[Claude-Code-Plugins]] — 「Claude Code 가 스스로 하게 된 것」 절에 함께 걷은 기능과 대체 설정이 모여 있습니다.
- [[Plugin-Authoring-Guide]] — §12.1 에 이 플러그인을 단일 훅 플러그인의 예로 남겨 두었습니다.
- [[Plugin-System]]
