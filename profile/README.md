<!--
분류: 조직 프로필 README (github.com/foothold-project 첫 화면)
작성: Claude 작업자 (오흥재 지시, task_5ca367ec6f20) · 2026-12-19 20:4x
근거: 팀장 12/19 지시 (저장소 역할 · 링크) · 최종 발표 덱 (12/10) · foothold-go2 README
요지: 시뮬에서 학습한 험지 보행 정책을 실기 Go2 X 와 관제 앱까지 이은 FOOTHOLD 의 저장소 지도
상태: 초안
-->

## FOOTHOLD

**처음 보는 험지를 걷는 사족보행 로봇과, 그 로봇에게 임무를 맡기는 관제 플랫폼**

Isaac Lab 에서 강화학습한 보행 정책을 ONNX 계약으로 묶어 실기 Unitree Go2 X 의 Jetson 에 올리고, 웹 관제 앱에서 조종 · 임무 · 음성 명령으로 부립니다. 인공지능사관학교 7 기 실증 02 팀의 결과물이며, 2026-12-10 최종 발표에서 정보통신산업진흥원장상 (우수상) 을 받았습니다.

[라이브 앱](https://app.foothold-project.dev) · [연구 기록](https://foothold-project.vercel.app) · [GitHub](https://github.com/foothold-project)

<img src="media/real-before-after.gif" width="560" alt="실기 Go2 X. 왼쪽은 처음 올렸을 때 관절이 튀는 모습, 오른쪽은 실행 박자를 고친 뒤 걷는 모습">

```mermaid
flowchart LR
  L["foothold-lab<br/>학습 · 실험<br/>START · AME-2 정책"] --> G["foothold-go2<br/>실기 이식 계약<br/>ONNX 정책 묶음"]
  G --> A["foothold-app<br/>관제 웹 · 8830 서버<br/>Jetson 에이전트"]
  A --> R["실기 Go2 X"]
  L -. "공개 기록" .-> S["foothold-site"]
  B["foothold-brand<br/>디자인"] -.-> A
```

### 왜 저장소를 나눴나

- 학습 코드는 하루에도 여러 번 바뀌고, 성적은 시뮬 평가로 잽니다.
- 실기에 올리는 정책은 팀장이 고른 정본만 들어가고, 출력 대조와 sha256 으로 확인합니다.
- 관제 서비스는 발표 판 태그로 고정해 내보내고, 화면과 실기 연결로 시험합니다.

### 저장소

| 저장소 | 맡은 일 | 먼저 볼 것 |
|---|---|---|
| [**foothold-go2**](https://github.com/foothold-project/foothold-go2) | 실기 이식 계약과 정책 묶음. START m20500 · AME-2 m30001 을 Go2 X 에 올린 과정 | 기술 여정 · 실기와 시뮬 걸음 대조 |
| [foothold-lab](https://github.com/foothold-project/foothold-lab) | 학습 · 실험 연구 허브. 실험 카드 (EX-41 · EX-42) 와 계보 문서 | 재현 명령 · 실험 카드 |
| [foothold-app](https://github.com/foothold-project/foothold-app) | 관제 웹 · 8830 서버 · Jetson 에이전트. 모드 Classic · Sports · START · AME-2 | 구조 그림 · 발표 판 태그 `demo-1210-*` |
| [foothold-site](https://github.com/foothold-project/foothold-site) | 공개 연구 기록 사이트 (lab 에서 만들어 옮김) | [산출물](https://foothold-project.vercel.app/deliverables.html) |
| [foothold-brand](https://github.com/foothold-project/foothold-brand) | 로고 · 색 · 글꼴 | |

### 숫자 몇 개

| 무엇 | 값 |
|---|---|
| START (명령대로 걷기) | 13 가지 명령 × 지도 셋 시험에서 64 대 중 최소 63 대가 끝까지 섬 · 실기 Go2 X 보행 검증 |
| AME-2 (지형을 보고 넘기) | 12 가지 지형 × 10 단계 목표 도달 90.00 % (시뮬) |
| 출발점 대비 | 학습 밖 여덟 지형에서 NVIDIA rsl_rl 정책 43.9 % → 우리 MVP 88.5 % |
| 운용 시험 | 시뮬 로봇 16 대를 약 120 시간 관제 플랫폼으로 운용 |
