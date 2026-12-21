<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/foothold-project/foothold-brand/main/assets/logo/v1/foothold-lockup-primary-dark.svg">
    <img src="https://raw.githubusercontent.com/foothold-project/foothold-brand/main/assets/logo/v1/foothold-lockup-primary-light.svg" width="360" alt="FOOTHOLD">
  </picture>
</p>

<h3 align="center">A quadruped robot that walks terrain it has never seen, and a control platform for giving it missions</h3>

<p align="center"><a href="README.md">한국어</a> · <b>English</b></p>

<p align="center">
  <b>Hiring demo</b> (no account needed · simulated robots) ·
  <a href="https://demo.foothold-project.dev"><b>Try it</b></a> ·
  <a href="https://foothold-project.vercel.app/hiring-demo#/video"><b>Watch the recordings</b></a> (Korean)
</p>

<p align="center">
  <a href="https://app.foothold-project.dev"><b>Operations app</b></a> (login required) ·
  <a href="https://foothold-project.vercel.app"><b>Research log</b></a> ·
  <a href="https://foothold-project.vercel.app/deliverables.html"><b>Deliverables</b></a> ·
  <a href="https://github.com/foothold-project/foothold-go2/releases/tag/policies-1210"><b>Policy files</b></a>
</p>

<p align="center">
  <img src="assets/hero4.gif" width="800" alt="Four panels. The real Go2 X with joints jerking from latency when the policy first ran on the Jetson, the same policy walking after the execution timing was fixed, the 2026-11-23 real joint log replayed in simulation, and the real video at the same moment">
</p>

<p align="center"><sub>The START policy on a real Go2 X. At first control latency made the joints jerk; after fixing the execution timing the same policy walked. The right two panels are the 11/23 real joint log (2.0 to 12.0 s) and that log replayed in simulation, time-aligned.</sub></p>

We trained two locomotion policies with reinforcement learning in Isaac Lab, packed them as ONNX contracts, and put them on the Jetson inside a Go2 X. A web control app drives the robot, assigns missions and takes voice commands. START m20900 walked on the real robot. For AME-2, teacher m30001 walks in simulation, and the student m20000 distilled from it, plus its mapper, ran depth processing on the Jetson. We did not get to the START-to-AME-2 handover or real-robot walking tests. From 12/03 06:21 to 12/08 09:52 (about 120 hours of wall-clock time), 16 simulated robots took 2,237 missions from the platform's schedule and completed 1,525. This is the work of demonstration team 02 of AI Academy cohort 7, and it received the Excellence Award (President of NIPA) at the final presentation on 2026-12-10.

| Timeline | Repository started 2026-08-07 · work began 08-20 · MVP midterm 09-30 · final presentation 12-10 |
|---|---|
| Training hardware | START on one RTX 5080 with 3,072 envs, two cards with 3,072 each (6,144) from EX-42 E0 on 11/11 · AME-2 on a Runpod RTX 4090 |

<h3 align="center">Team</h3>

| Name | Position | Work |
|---|---|---|
| Oh Heungjae (오흥재), lead | Physical AI Robotics Lead | Team lead · START locomotion training · real Go2 X integration |
| Lim Seokheon (임석헌) | Robot Learning Engineer | AME-2 quadruped port · rough-terrain policy training |
| Oh Hyeonmin (오현민) | Robot Operations Engineer | Robot control, connectivity, and the app/simulation integration |
| Lee Minwoo (이민우) | Autonomous Navigation Engineer | LiDAR-based autonomous navigation (Point-LIO · SLAM · Nav2 · A*) |

Team structure and roles are in the [team document](https://github.com/foothold-project/foothold-lab/blob/main/deliverables/final/team-roles.md) (Korean).

&nbsp;

<h3 align="center">One app for the whole control platform</h3>

<table>
  <tr>
    <td width="25%" valign="top"><img src="assets/app-1-control.gif" alt="Control view"><br><b>Control</b><br><sub>Many robots on one screen</sub></td>
    <td width="25%" valign="top"><img src="assets/app-2-robot.gif" alt="Robot tab"><br><b>Robot tab</b><br><sub>What the robot sees and how it actually steps, in 3D</sub></td>
    <td width="25%" valign="top"><img src="assets/app-3-mission3d.gif" alt="Mission 3D stages"><br><b>Mission 3D stages</b><br><sub>Check each stage of a mission in 3D</sub></td>
    <td width="25%" valign="top"><img src="assets/app-4-day24.gif" alt="24-hour schedule"><br><b>24-hour schedule</b><br><sub>Split a day's work across robots</sub></td>
  </tr>
  <tr>
    <td valign="top"><img src="assets/app-5-rehearsal.gif" alt="Rehearsal run"><br><b>Rehearsal run</b><br><sub>Run the day in simulation before handing it over</sub></td>
    <td valign="top"><img src="assets/app-6-report.gif" alt="Report comparison"><br><b>Report comparison</b><br><sub>Points out where plan and reality differ</sub></td>
    <td valign="top"><img src="assets/app-7-record.gif" alt="Replay"><br><b>Replay</b><br><sub>Replay a fall in simulation with 3D joints</sub></td>
    <td valign="top"><img src="assets/app-8-scan.gif" alt="Map scan"><br><b>Map scan</b><br><sub>Site map and measured map in one place</sub></td>
  </tr>
</table>

<p align="center"><sub>The app screens are in Korean.</sub></p>

&nbsp;

<h3 align="center">Repositories</h3>

<p align="center">
  <img src="assets/repos.en.png" width="820" alt="Checkpoints trained in foothold-lab are packed into ONNX bundles by foothold-go2, and foothold-app uses them to move the real Go2 X. foothold-site is the public log, foothold-brand the design">
</p>

Training code changes several times a day and is measured by simulation evaluation. Only release policies go onto the robot, checked by output comparison and sha256. The control service is pinned to a presentation tag and tested through its screens and the robot link. That is why the three live in separate repositories.

| Repository | What it does |
|---|---|
| [**foothold-go2**](https://github.com/foothold-project/foothold-go2) | Transfer to the real Go2 X. Packs policies into ONNX contracts and compares simulated and real gaits. Unlike the START paper, we trained all 13 base commands to work in all three map modes; the process and decisions are here |
| [foothold-lab](https://github.com/foothold-project/foothold-lab) | Training and experiment hub. Experiment cards and lineage notes from the rsl_rl starting point through EX-40~42, AME-2 and HiPAN |
| [foothold-app](https://github.com/foothold-project/foothold-app) | Control web, control server, Jetson agent. Modes Classic · Sports · START · AME-2 |
| [foothold-site](https://github.com/foothold-project/foothold-site) | Public research log site |
| [foothold-brand](https://github.com/foothold-project/foothold-brand) | Logo, color, type |

foothold-go2, foothold-lab and foothold-app each have an English README (`README.en.md`). Most research documents and reports are in Korean.
