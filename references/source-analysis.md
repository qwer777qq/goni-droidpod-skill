# 영상과 공개 소스 분석 근거

확인: 2026-12-26 KST. 원본은 [허드 AI 영상](https://www.youtube.com/watch?v=57wGPSrlNj0), 길이 673초. Aside YouTube 기능으로 설명과 타임스탬프 자막을 조회했다. 전체 영상 재생·음성 청취·프레임 검수는 하지 않았다. 자막 일부 종료 시각이 영상 길이를 넘는 오류가 있어 시작 시각과 설명란 챕터를 참고했다. 자막 전체를 재배포하지 않는다.

공개 소스: [HyunSeob/droidpod](https://github.com/HyunSeob/droidpod), MIT, Copyright 2026 HyunSeob. 분석 커밋 `f4ad2f63164fd6d7e577d8ab4c93412dcf18564a`. 조회 시 최신 릴리스는 [v0.14.0](https://github.com/HyunSeob/droidpod/releases/tag/v0.14.0); 분석한 main 커밋과 릴리스 바이너리는 같은 것으로 취급하지 않는다.

## 확인한 기능 경로

| 기능 | 근거 | 판정 |
|---|---|---|
| AI → 폰 MCP 도구 → Android RPC | [mcp_tools.go](https://github.com/HyunSeob/droidpod/blob/f4ad2f63164fd6d7e577d8ab4c93412dcf18564a/tsfunnel/mcp_tools.go#L30), docs/development.md | 소스·공식 설계 확인 |
| 화면 탐색·입력 | [RpcDispatcher.java](https://github.com/HyunSeob/droidpod/blob/f4ad2f63164fd6d7e577d8ab4c93412dcf18564a/android-app/src/me/hyunseob/droidpod/RpcDispatcher.java#L612), PhoneAccessibilityService | dispatch에서 트리·클릭·입력 분기 확인 |
| 화면이 꺼진 알림 확인 | mcp_tools.go의 phone_notifications → get_notifications, screenNone; RpcDispatcher → NotificationBridgeService | 화면 조작 경로와 분리된 구현 확인; 실제 폰 미시험 |
| 인라인 답장 | [NotificationBridgeService.java](https://github.com/HyunSeob/droidpod/blob/f4ad2f63164fd6d7e577d8ab4c93412dcf18564a/android-app/src/me/hyunseob/droidpod/NotificationBridgeService.java#L496) | Android RemoteInput 사용 확인 |
| 답장 중복 방지 | 같은 파일 operation_id 검사, duplicate_suspected, app_acknowledged | 호출 의미 확인; 수신·읽음 보장으로 확대하지 않음 |
| 새로운 보호 앱 설정 | README Quick start, AGENTS.md Sensitive App Guard | 신규 설치는 빈 목록; 소유자 선택 필요 |
| 기기 연결 | docs/agent-setup.md, README | 공식 절차 확인; 실제 OAuth·MCP 연결 미수행 |

구조는 AI 클라이언트 → 폰의 Go MCP 서버 → Android 서비스이며 화면 작업과 알림 작업을 나눈다. 폰에서 서버가 실행되므로 별도 PC가 반드시 켜져 있어야 하는 ADB형 구성과 다르다. AI 클라이언트 자체의 실행 환경과 사용료가 사라진다는 의미는 아니다.

## 영상 구간과 운영 규칙

- 02:06경: 앱 매물 비교 사례 → 검색 결과·가격·상태를 각각 읽고 출처를 구분한다.
- 02:46경: 카톡 알림 답장 사례 → 알림 인라인 답장을 우선하되 지정 대화를 확인한다.
- 03:44경: MCP와 접근성 기반 동작 → 화면 트리를 우선하고 필요한 경우 이미지를 확인한다.
- 04:37~07:44경: 설치·연결 → 현재 공식 설치 문서로 갱신해 안내한다.
- 07:44경: 보호 기능 설명 → 영상 당시의 자동 보호 설명과 현재 빈 보호 목록을 구분한다.
- 09:58경: 화면 조작·기기 호환 한계 → 알림 답장과 화면 잠금 상태의 제약을 별도 보고한다.

## 검증 범위

실시: 영상 설명·자막 조회, 원본 저장소·라이선스·커밋·릴리스 확인, 위 기능 파일의 정적 대조, 스킬 구조·참조 검사.

미실시: APK 빌드·설치, 실제 폰·계정 연결, 카톡 송수신, 지원 기종 전체 시험. 보안 취약점 탐색이나 암호 분석은 수행하지 않았다. REA 6.5.0 CLI 가용성만 확인했으며 Java/Go 기능은 원본 코드로 직접 추적했다. REA 분석 evidence가 생성되었다고 주장하지 않는다.
