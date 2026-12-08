# SpotMicro Quadruped: RL Attempt → Classic Control

**소형 4족 로봇 SpotMicro의 보행을 IsaacLab 강화학습으로 시도하고, 실기에서는 전통 제어로 구동한 프로젝트** (SSAFY 프로젝트, 2026-01–02)

Velocity-tracking locomotion for a small servo-driven SpotMicro quadruped trained in IsaacLab. The RL policy did not transfer to the real robot, so the final robot walked with a classic gait controller.

<p align="center">
  <img src="media/rhythm_gait.gif" width="24%" alt="Kinematic rhythm gait">
  <img src="media/rl_sim2real.gif" width="60%" alt="RL sim2real attempt">
</p>
<p align="center"><sub>기구학 기반 리듬 보행 (전통 제어) · 강화학습 정책 sim2real 시도</sub></p>

## 🎬 영상

<table>
<tr>
<td align="center" width="50%"><a href="https://youtu.be/OLqVP53Pvm0"><img src="https://img.youtube.com/vi/OLqVP53Pvm0/hqdefault.jpg" width="100%" alt="기구학 기반 리듬 보행 (전통 제어, 실기)"></a><br>기구학 기반 리듬 보행 (전통 제어, 실기)</td>
<td align="center" width="50%"><a href="https://youtu.be/Rlxua2wxdw0"><img src="https://img.youtube.com/vi/Rlxua2wxdw0/hqdefault.jpg" width="100%" alt="강화학습 정책 sim2real 시도"></a><br>강화학습 정책 sim2real 시도</td>
</tr>
</table>

<sub>썸네일을 누르면 YouTube에서 재생됩니다.</sub>

> 전통 제어 코드 추가 예정

## 진행 과정

1. **로봇 모델:** SpotMicro URDF를 정리해 IsaacLab USD로 변환하고, 깊이 카메라(Astra 2) 마운트 모델을 추가했습니다.
2. **RL 학습:** IsaacLab velocity 태스크를 SpotMicro에 맞게 구성했습니다.
   - 평지·험지(rough) 환경, 센서 유무에 따른 관측 구성
   - 서보 특성에 맞춘 Ideal PD 액추에이터(Kp 40, Kd 5, 토크 한계 2.2 N·m)
   - RSL-RL PPO, SKRL 설정
3. **실기 적용 결과:** 학습한 정책은 실기에서 안정적으로 걷지 못했습니다. (원인 분석 추가 예정)
4. **전통 제어로 전환:** 실기 보행은 전통 제어로 구현했습니다. (제어 방식과 코드 추가 예정)

## 구성

| 경로 | 내용 |
|---|---|
| `isaaclab_velocity/velocity_env_cfg.py`, `mdp/` | velocity 태스크 공통 환경, 보상, 종료 조건, 커리큘럼 |
| `isaaclab_velocity/config/spot_micro/` | SpotMicro 로봇 설정, 평지·험지 환경, PPO 설정, URDF/USD |
| `isaaclab_velocity/config/spot_micro/rough_versions/chungmin/` | 직접 작성한 환경·로봇 설정 버전 |

## 기술 스택

IsaacLab, Isaac Sim, RSL-RL (PPO), SKRL, URDF/USD, Python
