# 팀 프로젝트 시뮬레이션 보행 학습 (본인 작성분)

SSAFY 14기 공통 프로젝트(팀 C101, 6인) 저장소 [qkrrlxor627/gae](https://github.com/qkrrlxor627/gae)에 본인 계정(`오충민`, `dhcndals3`)으로 커밋한 시뮬레이션 보행 학습 파일을 옮겨 정리했습니다. 팀 저장소에서는 이후 폴더 정리로 이 파일들이 삭제되어 있어, 2026-01-30 병합 커밋 `f9841e3` 시점의 내용을 그대로 가져왔습니다(코드 내용 수정 없음, 모델 파일만 `models/`로 이동).

팀 README의 본인 담당: **시뮬레이션 보행 환경 구성 및 검증**

## 파일

| 경로 | 내용 | 팀 저장소 원래 위치 · 커밋 |
|---|---|---|
| `walking_in_sim/spotmicro_quad.py` | SpotMicro 로봇·액추에이터 설정 (Ideal PD, Kp 80, Kd 1, 토크 한계 2.5 N·m) | `walking in sim/` · `5a7ee81` (01-23) |
| `walking_in_sim/flat_env_cfg.py` | 평지 보행 보상 환경 | `walking in sim/` · `f288b7b` (01-23) |
| `walking_in_sim/rough_env_cfg.py` | 험지 보행 보상 환경, 지형 난이도 커리큘럼 | `walking in sim/` · `3ff55ed` (01-23) |
| `walking_in_sim/flat_spot_env.py` | PPO 학습 환경: 롤·피치 자세, 발 공중 시간, 발 높이, 트롯 접촉 위상 보상 직접 정의 | `walking in sim/` · `f026867` (01-30) |
| `walking_in_sim/models/model_13500.pt` | 험지 보행 모델 (커밋 메시지: demo_walking_rough_model) | `walking in sim/` · `e79d493` (01-23) |
| `walking_in_sim/models/model_20000.pt` | 보행 모델 (커밋 메시지: 쫑쫑 보행 걷기모델) | `walking in sim/` · `b122db1` (01-30) |
| `walking_in_sim/models/model_30300.pt` | 보행 모델 (커밋 메시지: 발 살짝씩 올리는 모델, 데모버전) | `walking in sim/` · `4a6ab84` (01-30) |
| `early_env/env.py` | 초기 Isaac Sim 로봇 환경 설정 | `aiot_GAE/chung/` · `99022e0` (01-23) |
| `early_env/play_sine_wave.py` | 관절에 사인파 각도를 넣어 몸체 높이를 확인하는 테스트 | `aiot_GAE/chung/` · `d6d7419` (01-23) |
| `early_env/rsl_cl_cfg.py` | RSL-RL PPO 학습 설정 (actor·critic 512-256-128, 2500 iteration) | `aiot_GAE/chung/` · `f73a6de` (01-23) |

## 험지 보상 설정 (`rough_env_cfg.py`)

| 보상 항목 | 가중치 |
|---|---|
| 선속도 추종 `track_lin_vel_xy_exp` | 7.0 |
| 각속도 추종 `track_ang_vel_z_exp` | 2.5 |
| 발 공중 시간 `feet_air_time` | 5.0 |
| 수직 속도 `lin_vel_z_l2` | −0.5 |
| 롤·피치 각속도 `ang_vel_xy_l2` | −0.05 |
| 자세 `flat_orientation_l2` | −1.0 |
| 액션 변화량 `action_rate_l2` | −0.05 |

팀 문서 [`rl_ws/docs/sim_RL.md`](https://github.com/qkrrlxor627/gae/blob/develop/rl_ws/docs/sim_RL.md) 8.7절은 이 설정을 "참조 환경(ohchungmin_ssafy)"으로 두고 다른 학습 환경과 비교합니다. 그 문서는 발 공중 시간 가중치(0.01 대비 5.0)를 걷는 동작 학습의 핵심 차이로 짚었습니다.

## 참고

- 코드는 Isaac Lab 컨테이너 경로(`/workspace/IsaacLab/...`)를 기준으로 작성되어 있어, 실행하려면 `spotmicro_quad.py`의 `usd_path`를 로컬 경로로 바꿔야 합니다.
- 실기 sim2real 실행 코드(팀)는 포함하지 않았습니다. 실기 사인파 리듬 보행(본인) 코드는 팀 저장소에 커밋되지 않아 남아 있지 않습니다.
