# SpotMicro Quadruped: RL Attempt → Classic Control

**소형 4족 로봇 SpotMicro의 보행을 IsaacLab 강화학습으로 시도하고, 실기에서는 전통 제어로 구동한 프로젝트** (SSAFY 14기 공통 프로젝트, 팀 C101 6인, 2026-01–02)

Velocity-tracking locomotion for a small servo-driven SpotMicro quadruped trained in IsaacLab. The RL policy did not transfer to the real robot, so the team ran the final robot with a kinematic gait based on the open-source SpotMicroAI.

> **본인 담당:** 시뮬레이션 보행 환경 구성·보상 설계·검증 (팀 README 기준). 팀 저장소: [qkrrlxor627/gae](https://github.com/qkrrlxor627/gae) · 본인 커밋 파일 정리: [`team_sim/`](team_sim/)

<p align="center">
  <img src="media/rhythm_gait.gif" width="24%" alt="Kinematic rhythm gait">
  <img src="media/rl_sim2real.gif" width="60%" alt="RL sim2real attempt">
</p>
<p align="center"><sub>기구학 기반 리듬 보행 (팀, 전통 제어) · 강화학습 정책 sim2real 시도 (팀)</sub></p>

## 🎬 영상

<table>
<tr>
<td align="center" width="50%"><a href="https://youtu.be/OLqVP53Pvm0"><img src="https://img.youtube.com/vi/OLqVP53Pvm0/hqdefault.jpg" width="100%" alt="기구학 기반 리듬 보행 (팀, 전통 제어, 실기)"></a><br>기구학 기반 리듬 보행 (팀, 전통 제어, 실기)</td>
<td align="center" width="50%"><a href="https://youtu.be/Rlxua2wxdw0"><img src="https://img.youtube.com/vi/Rlxua2wxdw0/hqdefault.jpg" width="100%" alt="강화학습 정책 sim2real 시도 (팀)"></a><br>강화학습 정책 sim2real 시도 (팀)</td>
</tr>
</table>

<sub>썸네일을 누르면 YouTube에서 재생됩니다.</sub>

## 진행 과정

1. **로봇 모델:** SpotMicro URDF를 정리해 IsaacLab USD로 변환하고, 깊이 카메라(Astra 2) 마운트 모델을 추가했습니다.
2. **RL 학습:** IsaacLab velocity 태스크를 SpotMicro에 맞게 구성했습니다.
   - 평지·험지(rough) 환경, 센서 유무에 따른 관측 구성
   - 서보 특성에 맞춘 Ideal PD 액추에이터(Kp 40, Kd 5, 토크 한계 2.2 N·m)
   - RSL-RL PPO, SKRL 설정
3. **본인 시뮬레이션 학습 (`team_sim/`):** 로봇·액추에이터 설정, 평지·험지 보상 환경과 지형 커리큘럼, 트롯 접촉 위상·발 높이 보상을 직접 정의한 PPO 환경을 만들고 보행 모델을 학습했습니다. 팀 문서는 이 보상 설정을 다른 학습 환경의 참조 기준으로 사용했습니다.
4. **실기 적용 결과 (팀):** 학습한 정책은 실기에서 안정적으로 걷지 못했습니다.
5. **전통 제어로 전환 (팀):** 실기 보행은 오픈소스 [SpotMicroAI](https://github.com/FlorianWilk/SpotMicroAI) 계열 기구학 보행 코드를 로봇에 맞게 설정해 구동했습니다. 이 코드는 이 저장소에 포함하지 않았습니다.

## 구성

| 경로 | 내용 |
|---|---|
| `isaaclab_velocity/velocity_env_cfg.py`, `mdp/` | velocity 태스크 공통 환경, 보상, 종료 조건, 커리큘럼 |
| `isaaclab_velocity/config/spot_micro/` | SpotMicro 로봇 설정, 평지·험지 환경, PPO 설정, URDF/USD |
| `isaaclab_velocity/config/spot_micro/rough_versions/chungmin/` | 직접 작성한 환경·로봇 설정 버전 |
| `team_sim/` | 팀 저장소에 본인 계정으로 커밋한 시뮬레이션 학습 코드와 학습 모델 3개 ([설명](team_sim/README.md)) |

## 기술 스택

IsaacLab, Isaac Sim, RSL-RL (PPO), SKRL, URDF/USD, Python
