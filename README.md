# 고니 DroidPod 스킬

안드로이드 공기계의 앱 조작과 알림 답장을 위한 한국어 에이전트 스킬입니다. [원본 DroidPod](https://github.com/HyunSeob/droidpod)는 HyunSeob의 MIT 오픈소스이며, 이 저장소는 영상·공개 소스에서 확인한 기능을 운영 절차로 정리한 별도 패키지입니다.

## 설치

이 저장소를 내려받고 `SKILL.md`와 `references/`를 함께 아래 폴더에 복사합니다.

- Codex: `~/.codex/skills/goni-droidpod/`
- Claude Code: `~/.claude/skills/goni-droidpod/`

기존 같은 이름의 스킬이 있다면 먼저 내용을 비교하고 백업합니다. 새 세션에서 스킬을 불러옵니다. **폰 앱과 MCP 연결은 별도입니다.** [공식 설치 페이지](https://hyunseob.github.io/droidpod/install.html)와 [연결 안내](references/setup.md)를 따릅니다.

사용 예: “goni-droidpod 스킬로 내 공기계 연결 상태를 확인하고 카톡 알림을 요약해 줘. 답장은 초안만 만들어 줘.” 실제 전송 요청에는 대화 상대와 내용을 지정합니다.

[스킬 본문](SKILL.md) · [분석 근거와 미검증 범위](references/source-analysis.md)

이 패키지는 고니용 운영 문서입니다. DroidPod·Tailscale·각 AI 서비스와의 공식 제휴를 뜻하지 않습니다. 원본 APK·소스·개인 대화·인증값을 포함하지 않습니다.
