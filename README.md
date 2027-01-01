# Zhengyang Dong (董正阳)

**Robotics Software Engineer** — Manipulation, Visual Servoing, Inverse Kinematics & Zero-Shot Sim2Real VLA  
Shanghai, China · [Portfolio](https://al-1s.top/portfolio/) · [Email](mailto:dongzhengyang114@gmail.com)

I build deterministic control, visual servoing, kinematic calibration, and Sim2Real manipulation systems for real robots—focusing on closing the gap between prototypes and physical hardware (gravity sag, IR depth holes, zoom defocus, tracking dropouts, and camera-to-sim misalignment).

---

## Flagship Real-Hardware Systems

### 1. [carm-open-vocab-servo](https://github.com/0X30EF9/carm-open-vocab-servo) · Manipulation & Zero-Shot Sim2Real VLA
- **Visual-Servo Peg-in-Hole (`main`)**: SAM3 open-vocab segmentation + 10-pose $AX=XB$ hand-eye self-leveling (`2.531° → 0.0000°`) + Eye-in-Hand PBVS + `SmartGripper` stall/torque fusion on CVTE CARM A3 + Aurora 930. Grasped unseen IR-absorbing black tape (`69.6%` depth holes) on try #1; **`~1.5 mm` radial-clearance peg-in-hole** seated flush (`|dXY| = 0.21 mm`, `|dFz| = 0.63 N`).
- **Zero-Shot Sim2Real SmolVLA ([`sim` branch](https://github.com/0X30EF9/carm-open-vocab-servo/tree/sim/sim2real_vla))**: 1:1 calibrated MuJoCo digital twin (`0.007 mm` FK match, `< 2 px` `wrist_cam` principal-point & extrinsics alignment) + automated domain-randomized Oracle collection (0 real demos, 0 manual teleop) + decoupled two-stage SmolVLA v7 (`3.26 GB` VRAM). Real-arm 10-trial autonomous relocation benchmark: **`8/9 (88.9%)` distinct-pose first-attempt / `9/10 (90.0%)` with 1 autonomous retry**, **`7.8 mm`** median 2D error (`+0.9 mm` X bias). ([Offline CI](https://github.com/0X30EF9/carm-open-vocab-servo/actions))

### 2. [b2-ptz-visual-servo](https://github.com/0X30EF9/b2-ptz-visual-servo) · Cross-Platform Depth-Free RGB IBVS
- Hardware-agnostic SLAM 6DoF feedforward + depth-free RGB IBVS (6D spatial fingerprint registry, dual-mask NCC ambiguity rejection, regression revert guard, adaptive focus settle).
- **Unitree B2 Field Patrol** ([field report](https://github.com/0X30EF9/b2-ptz-visual-servo/blob/main/docs/field_validation_20261214.md)): 91 intercepted moves / 48 visual-servo runs — **`40` improved / `0` regressed**, median error `268.4 → 20.0 px` (`-92.5%`), cycle time `-36.5%`.
- **Cross-Platform 6-DoF CARM A3 Wrist `(J4, J5)`**: unmodified core converged **3/3 in 2 moves** (`90.9 → 3.4 px`, `122.3 → 2.3 px`, `156.7 → 3.3 px`). ([CI](https://github.com/0X30EF9/b2-ptz-visual-servo/actions))

### 3. [platform_ik](https://github.com/0X30EF9/platform_ik) · Multi-Robot Pinocchio IK & Kinematic Calibration
- Hardware-agnostic analytic LM position IK, QP velocity IK, ArUco 6D kinematic self-calibration, and `0.113 ms` self-collision checking across 7 robot morphologies.
- Identified CVTE CARM A3 analytic URDF from controller probes (**`0.00297 mm`** mean FK err over 100 poses); LM IK **`0.140 ms`** median (`7.0×` faster than vendor WS IK) + fixed-seed, near-limit, and unreachable stress suite; real-arm 50 Hz circle radial err **`0.404 mm`** mean (`0.429 mm` RMSE). ([CI](https://github.com/0X30EF9/platform_ik/actions))

### 4. [vr_pose_bridge](https://github.com/0X30EF9/vr_pose_bridge) · Safety-Bounded 100 Hz Teleoperation Bridge
- Dual-arm/single-arm teleoperation bridge (64-node mocap & Unity/OpenXR JSON UDP) with publication-boundary safety state machine (clutch re-anchor, tracking-loss latch) and `platform_ik` backend.
- End-to-end UDP → parse → clutch → IK → safety **`0.513 ms`** median (`0.0000 rad` re-anchor jump); live 50 Hz CARM A3 streaming (**`3.692 mm / 0.563°`** lag-comp RMSE). ([CI](https://github.com/0X30EF9/vr_pose_bridge/actions))

### Supporting Case Studies
- **[rk3566-qwen-npu-prefill](https://github.com/0X30EF9/rk3566-qwen-npu-prefill)**: C++ `LD_PRELOAD` RKNN NPU MatMul acceleration on 2 GB RAM RK3566 (`0.5B` prefill `29.20 s → 8.20 s`; `1.5B` cached TTFT `1.02–1.49 s`, [benchmarks](https://github.com/0X30EF9/rk3566-qwen-npu-prefill/blob/main/docs/benchmarks.md)).
- **[imu_yzf143_ros2](https://github.com/0X30EF9/imu_yzf143_ros2)**: ROS 2 serial IMU driver with disconnect/reconnect stale-frame flush and ROS-time timeout recovery tests.

---

## Hardware Validation Snapshots

| 1.5 mm Peg-in-Hole (`carm-open-vocab-servo` `main`) | Zero-Shot Sim2Real SmolVLA v7 (`carm-open-vocab-servo` `sim`) |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/0X30EF9/carm-open-vocab-servo/main/assets/videos/insert_1_5mm_hole.gif" alt="1.5mm clearance peg-in-hole insertion" width="260" /> | <img src="https://raw.githubusercontent.com/0X30EF9/carm-open-vocab-servo/sim/sim2real_vla/assets/sim2real_v7_overview.jpg" alt="Zero-shot Sim2Real SmolVLA v7 overview" width="460" /> |

| Field Ultrasonic Flowmeter Open-Loop vs Visual Servo (`b2-ptz-visual-servo`) |
| :---: |
| <img src="https://raw.githubusercontent.com/0X30EF9/b2-ptz-visual-servo/main/captures/field_20261214/field_flowmeter_before_after.jpg" alt="Real-field ultrasonic flowmeter open-loop vs visual servo comparison" width="600" /> |

---

## Core Technical Stack

- **Kinematics & Control**: Pinocchio (analytic LM / QP velocity IK), OMPL, Coal, 6D kinematic self-calibration, Eye-in-Hand $AX=XB$ calibration, depth-free RGB IBVS, force-guarded insertion.
- **Embodied AI & Simulation**: MuJoCo (1:1 calibrated digital twin, `implicitfast`, domain randomization), LeRobot / SmolVLA Flow-Matching Action Expert, SAM3 open-vocab segmentation.
- **Systems & Edge**: ROS 2 Humble, C++17, Python, Linux (`systemd`, TCP/UDP, CAN/RS485), Docker, Jetson Orin Nano, RK3566 (RKNN NPU / `llama.cpp`), STM32.
