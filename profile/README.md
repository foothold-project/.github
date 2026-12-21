<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/foothold-project/foothold-brand/main/assets/logo/v1/foothold-lockup-primary-dark.svg">
    <img src="https://raw.githubusercontent.com/foothold-project/foothold-brand/main/assets/logo/v1/foothold-lockup-primary-light.svg" width="360" alt="FOOTHOLD">
  </picture>
</p>

<h3 align="center">처음 보는 험지를 걷는 사족보행 로봇, 그리고 그 로봇에게 임무를 맡기는 관제 플랫폼</h3>

<p align="center"><b>한국어</b> · <a href="README.en.md">English</a></p>

<p align="center">
  <b>채용 데모</b> (계정 불필요 · 모의 기체) ·
  <a href="https://demo.foothold-project.dev"><b>바로 체험</b></a> ·
  <a href="https://foothold-project.vercel.app/hiring-demo#/video"><b>영상으로 보기</b></a>
</p>

<p align="center">
  <a href="https://app.foothold-project.dev"><b>운영 앱</b></a> (로그인 필요) ·
  <a href="https://foothold-project.vercel.app"><b>연구 기록</b></a> ·
  <a href="https://foothold-project.vercel.app/deliverables.html"><b>산출물</b></a> ·
  <a href="https://github.com/foothold-project/foothold-go2/releases/tag/policies-1210"><b>정책 파일</b></a>
</p>

<p align="center">
  <img src="assets/hero4.gif" width="800" alt="네 칸. 처음 Jetson 에 올렸을 때 지연으로 관절이 튀는 실기 Go2 X, 실행 박자를 고친 뒤 같은 정책으로 걷는 실기, 2026-11-23 실기 관절 기록을 시뮬에서 재생한 장면, 같은 시각의 실기 영상">
</p>

<p align="center"><sub>실기 Go2 X 에 올린 START 정책. 처음에는 제어 지연으로 관절이 튀었고, 실행 박자를 고친 뒤 같은 정책으로 걸었습니다. 오른쪽 두 칸은 11/23 실기 관절 기록 (2.0 ~ 12.0 초) 과 그 기록을 시뮬에서 재생한 것으로, 같은 시각에 맞춰 돌아갑니다.</sub></p>

Isaac Lab 에서 강화학습한 보행 정책 둘을 ONNX 계약으로 묶어 Go2 X 안의 Jetson 에 올렸고, 웹 관제 앱으로 조종 · 임무 · 음성 명령을 내립니다. START m20900 은 실기에서 걸었습니다. AME-2 는 teacher m30001 이 시뮬에서 걷고, 그 teacher 로 증류한 student m20000 과 mapper 를 Jetson 에 올려 깊이 처리를 돌렸습니다. START 에서 AME-2 로 넘어가는 연결과 실기 보행 검증은 하지 못했습니다. 12/03 06:21 ~ 12/08 09:52 (벽시계 약 120 시간) 에는 시뮬 로봇 16 대가 이 플랫폼의 일정으로 임무 2,237 개를 받아 1,525 개를 끝냈습니다. 인공지능사관학교 7 기 실증 02 팀의 결과물이며, 2026-12-10 최종 발표에서 정보통신산업진흥원장상 (우수상) 을 받았습니다.

| 기간 | 2026-08-07 저장소 시작 · 08-20 착수 · 09-30 MVP 중간 발표 · 12-10 최종 발표 |
|---|---|
| 학습 장비 | START 는 RTX 5080 한 대 3,072 환경, EX-42 E0 (11/11) 부터 두 대 3,072 환경씩 (6,144) · AME-2 는 Runpod RTX 4090 |

<h3 align="center">팀</h3>

| 이름 | 포지션 | 맡은 일 |
|---|---|---|
| 오흥재 (팀장) | Physical AI Robotics Lead | 팀 총괄 · START 보행 정책 학습 · 실기 Go2 X 통합 |
| 임석헌 | Robot Learning Engineer | AME-2 사족보행 이식 · 험지 정책 학습 |
| 오현민 | Robot Operations Engineer | 로봇 관제 · 연결 · 앱 시뮬 통합 시스템 개발 |
| 이민우 | Autonomous Navigation Engineer | 라이다 기반 자율 주행 (Point-LIO · SLAM · Nav2 · A*) |

팀 구성과 역할은 [팀 구성 문서](https://github.com/foothold-project/foothold-lab/blob/main/deliverables/final/team-roles.md) 에 있습니다.

&nbsp;

<h3 align="center">하나의 앱에 담은 관제 플랫폼</h3>

<table>
  <tr>
    <td width="25%" valign="top"><img src="assets/app-1-control.gif" alt="관제 화면"><br><b>관제</b><br><sub>여러 로봇을 한 화면에서 봅니다</sub></td>
    <td width="25%" valign="top"><img src="assets/app-2-robot.gif" alt="로봇 탭"><br><b>로봇 탭</b><br><sub>로봇이 보는 것과 실제 걸음을 3D 그대로</sub></td>
    <td width="25%" valign="top"><img src="assets/app-3-mission3d.gif" alt="임무 3D 단계"><br><b>임무 3D 단계</b><br><sub>임무를 단계마다 3D 로 확인합니다</sub></td>
    <td width="25%" valign="top"><img src="assets/app-4-day24.gif" alt="24 시간 배정"><br><b>24 시간 배정</b><br><sub>하루 일정을 로봇마다 나눠 맡깁니다</sub></td>
  </tr>
  <tr>
    <td valign="top"><img src="assets/app-5-rehearsal.gif" alt="예행 모의 주행"><br><b>예행 모의 주행</b><br><sub>맡기기 전에 하루를 미리 돌려 봅니다</sub></td>
    <td valign="top"><img src="assets/app-6-report.gif" alt="보고서 비교"><br><b>보고서 비교</b><br><sub>예상과 실제가 다른 곳을 짚어 줍니다</sub></td>
    <td valign="top"><img src="assets/app-7-record.gif" alt="기록 다시 보기"><br><b>기록 다시 보기</b><br><sub>넘어진 순간을 시뮬과 3D 관절로 다시 봅니다</sub></td>
    <td valign="top"><img src="assets/app-8-scan.gif" alt="지도 스캔"><br><b>지도 스캔</b><br><sub>현장 지도와 실측 지도를 한곳에서</sub></td>
  </tr>
</table>

&nbsp;

<h3 align="center">저장소</h3>

<p align="center">
  <img src="assets/repos.png" width="820" alt="foothold-lab 이 학습한 저장본을 foothold-go2 가 ONNX 묶음으로 만들고, foothold-app 이 그것으로 실기 Go2 X 를 움직인다. foothold-site 는 공개 기록, foothold-brand 는 디자인">
</p>

학습 코드는 하루에도 여러 번 바뀌고 시뮬 평가로 잽니다. 실기에 올리는 정책은 정본만 들어가고 출력 대조와 sha256 으로 확인합니다. 관제 서비스는 발표 판 태그로 고정하고 화면과 실기 연결로 시험합니다. 그래서 셋을 다른 저장소에 두었습니다.

| 저장소 | 하는 일 |
|---|---|
| [**foothold-go2**](https://github.com/foothold-project/foothold-go2) | 실기 Go2 X 이식. 정책을 ONNX 계약으로 묶고 시뮬과 실기 걸음을 대조합니다. START 논문과 달리 기본 명령 13 가지를 지도 세 가지 모두에서 되게 학습한 과정과 판단이 여기 있습니다 |
| [foothold-lab](https://github.com/foothold-project/foothold-lab) | 학습 · 실험 허브. rsl_rl 출발점부터 EX-40~42, AME-2, HiPAN 까지 실험 카드와 계보 문서 |
| [foothold-app](https://github.com/foothold-project/foothold-app) | 관제 웹 · 관제 서버 · Jetson 에이전트. 모드 Classic · Sports · START · AME-2 |
| [foothold-site](https://github.com/foothold-project/foothold-site) | 공개 연구 기록 사이트 |
| [foothold-brand](https://github.com/foothold-project/foothold-brand) | 로고 · 색 · 글꼴 |
